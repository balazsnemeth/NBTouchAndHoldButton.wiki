## Introduction

This page is going to describe some CoreData and another background practices. It is slightly project specific, so the examples are get from the context of the HeyLets source to be more representative.
I tried to keep is short, but it's a complex topic, so fill free to check just the relevant part for you.

## CoreData in the Background

### Ground rules
#### Never passing managed objects between threads. 

This doesn’t just mean that you should never modify a managed object on another thread, but also that you should never read any properties from it. To pass around an object, pass its object ID and retrieve the object from the context associated to the other thread. [\[1\]](http://www.objc.io/issue-2/common-background-practices.html)

Example service of UserProfileManager: **Wrong way: Pass the `loggedInUser` MO to get the objectID. Right way: used `loggedInUserMOID` NSManagedObjectID to get the object from the context.**


![bad example how you pass around a MOC from different thread ](https://cloud.githubusercontent.com/assets/2070044/6316489/c35e3404-ba28-11e4-9457-355a0d631b44.png)

> Note: The right example is written to get the MOC as a dependency, it is a more clean helper approach.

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

1. OK





#### performBlock and performBlockAndWait

`performBlockAndWait` will always run in the calling thread. It is not create separated queue with a new autorelesepool. It does NOT use the internal queue of the MOC even if it specified as `NSPrivateQueueConcurrencyType` type.
`performBlock` is completely asynchronous. It will always enqueue the block onto the queue of the receiving MOC, and the block is wrapped within their own autorelease pool.

Using a MOC with NSPrivateQueueConcurrencyType it's necessary to do anything that touches it or objects that belong to it within performBlock: or performBlockAndWait: The NSMainQueueConcurrencyType is intended to allow normal messaging on the main thread; you only need to use -performBlock: when interacting with the context from a different thread. (Still-relevant parts of my original answer below.)[WWDC 2011 Session 303 (What's New in Core Data on iOS)](https://developer.apple.com/videos/wwdc/2011/)


## Minimal notes about RestKit in the project

## How to debug an invalid entity

## Summary

![logo_58](https://cloud.githubusercontent.com/assets/2070044/6316400/00111f14-ba25-11e4-94fe-e1f5f90cd1de.png)

##References

[1] [objc.io - Common Background Practices](http://www.objc.io/issue-2/common-background-practices.html)