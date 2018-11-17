## API
In OpenMAMA you can create a dictionary either from file or request it from the infrastructure. Take a look at the following code from mamalistenc.c:
```c
    // To load from a file    
    mamaDictionary_create (&gDictionary);
    mamaDictionary_populateFromFile(
            gDictionary,
            gDictFile);
```
or create dictionary subscription:
```c
    mamaDictionaryCallbackSet dictionaryCallback;
    dictionaryCallback.onComplete = completeCb; // gDictionaryComplete
    dictionaryCallback.onTimeout  = timeoutCb;  // Calls mama_stop
    dictionaryCallback.onError    = errorCb;    // Calls mama_stop

    /*
       The dictionary is created asychronously. The dictionary has been
       successfully retreived once the onComplete callback has been
       invoked.
    */
    result = mama_createDictionary (&gDictionary,
                                    gMamaDefaultQueue,/*Use the default event queue*/
                                    dictionaryCallback,
                                    // ...
                                    );

        /*
            Start dispatching on the default event queue. Dispatching on the
            queue is unblocked once one of the dictionary callbacks is invoked.
        */
    mama_start (gMamaBridge);

    if (!gDictionaryComplete)
    {
         // ...
    }
```
## OpenMAMA implementation and middleware bridge requirements
### Dictionary from a file
When dictionary is read from file OpenMAMA doesn't call bridge functions at all, all it does is just reads specified file in the following format:
```
FID|Field_Name|Field_Type
```
Note that all lines in dictionary file should be not longer than 255 characters.
### Dictionary from the infrastructure
When the client calls `mama_createDictionary`, OpenMAMA creates subscription with the following parameters:
```
source        = dictionary source string (third parameter to mama_createDictionary)
symbol        = "DATA_DICT"
type          = MAMA_SUBSC_TYPE_DICTIONARY
service level = MAMA_SERVICE_LEVEL_SNAPSHOT
```
Note: Unlike for regular subscriptions, for this one OpenMAMA doesn't call bridge's `...BridgeMamaSubscription_create` function.
When this subscription is processed, the following happens to middleware bridge (like for any other types of subscription):
1. Publisher is created to request the dictionary. Publisher parameters are: `root=_MDDD, source=subscription's source, symbol=DATA_DICT`
1. Two inboxes are created, one for initial request (the dictionary itself) and one for recap requests (not applicable).
1. Subscribe message is sent with the publisher and inbox #1 using `...BridgeMamaPublisher_sendFromInboxByIndex`
1. The publisher then should process this message to request the dictionary from the infrastructure
1. Once the reply from the infrastructure is received publisher should create a reply message and send a reply to the inbox provided above. Reply message should be set with the following parameters otherwise OpenMAMA will reject it:
```
message type (FID=1) = MAMA_MSG_TYPE_DDICT_SNAPSHOT
message status (FID=2) = MAMA_MSG_STATUS_OK
``` 