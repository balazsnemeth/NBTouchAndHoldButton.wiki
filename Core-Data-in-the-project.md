## Introduction

This page is going to describe some CoreData practices. It is slightly project specific: the examples are get from the context of the HeyLets source code to be more representative.
I tried to keep is short, but it's a complex topic, so fill free to check just the relevant part for you.

## CoreData in the Background

#### Never passing managed objects between threads. 

This doesn’t just mean that you should never modify a managed object on another thread, but also that you should never read any properties from it. To pass around an object, pass its object ID and retrieve the object from the context associated to the other thread. [objc.io - Common Background Practices](http://www.objc.io/issue-2/common-background-practices.html)

Example service of UserProfileManager: **Wrong way: Pass the `loggedInUser` MO to get the objectID. Right way: used `loggedInUserMOID` NSManagedObjectID to get the object from the context.**

![bad example how you pass around a MOC from different thread ](https://cloud.githubusercontent.com/assets/2070044/6316489/c35e3404-ba28-11e4-9457-355a0d631b44.png)

> The right example is written to get the MOC as a dependency, it is a more clean helper approach.

```objc
-(BOOL)isThisMemberTheLoggedInUser:(CDMember *)member onContext:(NSManagedObjectContext *)context{
    NSAssert(member,@"Member must be specified to check it is the logged in user!");
    NSAssert(member.managedObjectContext == context,@"'member' (MO) must belong to the 'context' (MOC)!");
    
    //To keep it simple the error handling is ignored, but it is still mandatory on production code!
    CDMember *localLoggedInUser = (CDMember *)[context existingObjectWithID:self.loggedInUserMOID error:nil];
    
    if (localLoggedInUser && [member.memberID isEqualToNumber:localLoggedInUser.memberID] ){
        return YES;
    }
    
    return NO;
}
```

Make sure you** save the object into the store before getting the object ID**. Until saved, they're temporary, and you can't access them from another thread. Or obtain permanant IDs for the new objects using the `obtainPermanentIDsForObjects:error:` service of MOC.
> RestKit is going to obtain permanant IDs in the `saveToPersistentStore:` function. That's the reason why we can use the obejctID-s safely of objects mapped and persist by RestKit.



#### Concurrency type of MOC

In modern code, you should initialize managed object contexts with either the `NSPrivateQueueConcurrencyType` or the `NSMainQueueConcurrencyType`. The third concurrency type constant, `NSConfinementConcurrencyType`, is for legacy code, it is not recommended to use. A MOC with `NSPrivateQueueConcurrencyType` or `NSMainQueueConcurrencyType` it's necessary to do anything that touches it or objects that belong to it within `performBlock:` or `performBlockAndWait:`. 

#### performBlock and performBlockAndWait

`performBlock:` and `performBlockAndWait:` ensure the block operations are executed on the queue specified for the context. It is not required anymore to create a main or background queue for the MOC manually, the MOC has an internal queue corresponding it's concurrency type.

`performBlockAndWait` will always run in the calling thread. It is not create separated queue with a new autorelesepool. It does NOT use the internal queue of the MOC even if it specified as `NSPrivateQueueConcurrencyType` type.
`performBlock` is completely asynchronous. It will always enqueue the block onto the queue of the receiving MOC, and the block is wrapped within their own autorelease pool.

For MOC with `NSPrivateQueueConcurrencyType` or `NSMainQueueConcurrencyType` :

The contexts using the queue-based concurrency types must be used in conjunction with two new methods: `performBlock:` and `performBlockAndWait:`. It's necessary to do **anything that touches it or objects that belong to it within a block to pass to one of these methods** (including initialization such as setting the persistent store coordinator and so on). The **one exception** is: if your code is executing on the main thread, you can invoke methods on the main queue style contexts directly instead of using the block based API. [CoreData Release Notes for iOS5](http://developer.apple.com/library/ios/#releasenotes/DataManagement/RN-CoreData/_index.html)



A background operation would look like this (without any manual dispatching):

```objc
NSMangedObjectContext *temporaryContext = [[NSManagedObjectContext alloc] initWithConcurrencyType:NSPrivateQueueConcurrencyType];
temporaryContext.parentContext = mainMOC;
 
[temporaryContext performBlock:^{
   // do something that takes some time asynchronously using the temp context
 
   // push to parent
   NSError *error;
   if (![temporaryContext save:&error])
   {
      // handle error
   }
 
   // save parent to disk asynchronously
   [mainMOC performBlock:^{
      NSError *error;
      if (![mainMOC save:&error])
      {
         // handle error
      }
   }];
}];
```

In the above example the lengthy operation is performed on a background queue. Once this is done and the changes are pushed to the parent via saveContext then there is also an asynchronous performBlock for saving the mainMOC. This again is happening on the correct queue as enforced by performBlock.

##### Use only `performBlockAndWait:` in the handler of `NSManagedObjectContextDidSaveNotification`:

Apple's docs for NSManagedObjectContextDidSaveNotification state:
> "You can only use the managed objects in this notification on the same thread on which it was posted."

Therefore, -performBlock should not be used to handle these notifications, but performBlockAndWait.
[Nested context concurrency issues](https://github.com/GrahamDennis/GDCoreDataConcurrencyDebugging/issues/4)

## A note about `managedObjectRequestOperationWithRequest:request:` service of RestKit

The following service of RestKit is widely used in HeyLest project:

```objc
[[RKObjectManager sharedManager] managedObjectRequestOperationWithRequest:request
                                                         managedObjectContext:managedObjectContext
                                                                      success: ^(RKObjectRequestOperation *operation, RKMappingResult *mappingResult) {
                                                                          //Get the mapped object and call completion block
                                                                      }
                                                                      failure:^(RKObjectRequestOperation *operation, NSError *error) {
                                                                          //Call completion block with error
                                                                      }]; 
```

It is important to know, that **the `managedObjectContext` input parameter does not specify the MOC on which the operation will be performed!** Instead this MOC will be used as _the parent context_ of a new operation local `NSManagedObjectContext` with the `NSPrivateQueueConcurrencyType` concurrency type. Upon success, the private context will be saved and changes resulting from the object mapping will be 'pushed' to the given context. [RKObjectManager](http://restkit.org/api/latest/Classes/RKObjectManager.html#//api/name/managedObjectRequestOperationWithRequest:managedObjectContext:success:failure:)

## How to debug CD concurrency

The [GDCoreDataConcurrencyDebugging](https://github.com/GrahamDennis/GDCoreDataConcurrencyDebugging)  framework is really useful to debug concurrency issues.
Therefore the temporally overriding of the following functions in MO subclasses can be even useful: 

```objc
- (void)prepareForDeletion //override it if you have a conjecture that an entity is deleted on a wrong place.
- (void)didTurnIntoFault //override it if you have a conjecture that an entity is deallocated on a wrong place.
```

## Summary

![logo_58](https://cloud.githubusercontent.com/assets/2070044/6316400/00111f14-ba25-11e4-94fe-e1f5f90cd1de.png)

##References

* [objc.io - Common Background Practices](http://www.objc.io/issue-2/common-background-practices.html)
* [RKObjectManager](http://restkit.org/api/latest/Classes/RKObjectManager.html#//api/name/managedObjectRequestOperationWithRequest:managedObjectContext:success:failure:)
* [WWDC 2011 Session 303 (What's New in Core Data on iOS)](https://developer.apple.com/videos/wwdc/2011/)