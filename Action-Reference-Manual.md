Actions are an implementation of the design-by-contract approach to object orientation.  Common activities such as showing and hiding an object on the display, or reading and writing data, all have their own action interface.  The 'contract' exists in the strict objectives of each action, as documented here.  For instance, calling `Show` on a UI object will make it visible, in-line with our expectations.  If an action isn't applicable to the object then the contract is unsuported, and the call does nothing.

This document describes the available action interfaces, including the expectations of behaviour for the client, as well as implementation details of each contract.  

Where necessary, classes will often clarify the details of how they support their actions.  These details are documented in the class manuals.

# Client Actions

[`Activate`](#activate) [`Clear`](#clear) | [`Clipboard`](#clipboard) | [`CopyData`](#copydata) | [`Custom`](#custom) | [`DataFeed`](#datafeed) | [`Deactivate`](#deactivate) | [`Disable`](#disable) | [`DragDrop`](#dragdrop) | [`Draw`](#draw) | [`Enable`](#enable) | [`Flush`](#flush) | [`Focus`](#focus) | [`Free`](#free) | [`GetVar`](#getvar) | [`Hide`](#hide) | [`Init`](#init) | [`Lock`](#lock) | [`Move`](#move) | [`MoveToBack`](#movetoback) | [`MoveToFront`](#movetofront) | [`MoveToPoint`](#movetopoint) | [`Next`](#next) | [`Prev`](#Prev) | [`Query`](#query) | [`Read`](#read) | [`Redimension`](#redimension) | [`Redo`](#redo) | [`Refresh`](#refresh) | [`Rename`](#rename) | [`Reset`](#reset) | [`Resize`](#resize) | [`SaveImage`](#saveimage) | [`SaveSettings`](#savesettings) | [`SaveToObject`](#savetoobject) | [`Scroll`](#scroll) | [`ScrollToPoint`](#scrolltopoint) | [`Seek`](#seek) | [`SelectArea`](#selectarea) | [`SetField`](#setfield) | [`SetVar`](#setvar) | [`Show`](#show) | [`Signal`](#signal) | [`Sort`](#sort) | [`Undo`](#undo) | [`Unlock`](#unlock) | [`Write`](#write)


# Internal Actions

These actions are implemented for use internally, and must never be called from client code.

[`FreeWarning`](#freewarning) [`LostFocus`](#lostfocus) | [`NewChild`](#newchild) | [`NewObject`](#newobject) | [`NewOwner`](#newowner)

---

## Activate

`ERROR acActivate(Object)`

Calling this action causes an object to perform its "native activity". The activity in question can be extremely varied, as the Activate action is intentionally ambiguous.  Here are a few examples of what some existing classes do when their objects are activated:

|Class|Description|
|:-|:-|
|Sound|Plays audio data.|
|Script|Executes  object script files.|
|JoyPort|Reads the current status of the joyport device.|

The only way to  know what may result from calling the Activate action is to check the documentation for the class that the object belongs to.

Some objects will continue to perform their native activity after they return back to you - for example, activating a Sound object will cause it to  play audio in the background while you continue processing. If for some reason you wish to cancel an Activate action, you can attempt to stop  it with a [`Deactivate`](#Deactivate) call.

### Implementation

The Activate action is the most abstract of those that are available, which means that you are free to implement a support routine that does whatever you like (so long as it is in the spirit of the object's context).  For example, a `Music` class would play audio, a `Command` class would execute a command and an `Effect` class would start drawing graphics.

If your object performs an action that continues in the background after returning to the program, you may also want to support the Deactivate action to provide a cancellation service.

## Clear

`ERROR acClear(Object)`

This action will clear an object of all its data. While it is typically used to clear graphics, it can be used to erase any type of information.  Here some typical examples:

|Class|Description|
|:-|:-|
|File|Clears file data by reducing  the file length down to 0.|
|Text|Deletes all lines of text.|
|Bitmap|Clears the bitmap of graphics data.|

The state of the object will normally remain intact - so object settings will not be affected by a clear.

### Implementation

Clearing is an interesting action as it can have a very different meaning for each object.  Clearing a graphic for example will often leave a black area on the screen, while clearing a File might delete it from the file system. Depending on your object type, you will have to make the most logical decision as to how you might support this action.

## Clipboard

`ERROR acClipboard(Object, OBJECTID Clipboard, LONG Mode)`

|Name|Type|Description|
|:-|:-|:-|
|Clipboard|OBJECTID|Must refer to a valid clipboard object.|
|Mode|LONG|The mode that you want to use in shifting data between the target object and the clipboard system.|

The Clipboard action is used on objects for the purpose of shifting data between them and the standard clipboard system.  Generally, you should only use this action when the user has done something that requires it to be called, for instance, holding the CTRL+C keys to make a copy operation.

You will need to supply a reference to a valid clipboard object and indicate the operation mode when using this action.  The easiest way to find a valid clipboard object is to search the system for the 'SystemClipboard' object, which is automatically created when a UI object is created.  If this object does not exist, you have the option of creating a new clipboard object from scratch.  Please refer to the clipboard documentation for information on how the `Clipboard` class works.

Three modes are currently available for performing clip operations, as illustrated in the following table:

|Type|Description|
|:-|:-|
|CLIP_CUT|Cut (copy and delete) the currently selected data from the target object and copy it into the clipboard.|
|CLIP_COPY|Copy the currently selected data from the target object into the clipboard.|
|CLIP_PASTE|Paste the most recent data from the clipboard into the target object.|

The specifics of how a target object interacts with a clipboard is down to the developer of the object's class.  If you need more information on how an object might interface with the clipboard system, check its class documentation.

### Implementation

If you want to provide support for the system-wide clipboard service then you will need to write code for the Clipboard action.  This action is closely related to the `Clipboard` class, as you will be passed a clipboard object in the ClipboardID parameter and will be expected to interact with that object. The Mode reflects the type of action that you should perform.  Available Mode types are listed in the following table:

|Type|Description|
|:-|:-|
|CLIP_CUT|Cut (copy and delete) the currently selected data from the target object and copy it into the clipboard.|
|CLIP_COPY|Copy the currently selected data from the target object into the clipboard.|
|CLIP_PASTE|Paste the most recent data from the clipboard into the target object.|

Copy and cut operations are identical apart from the fact that cutting data will require you to delete the information after pasting it into the clipboard. To paste data into a clipboard, you can use any of the mechanisms supported by the `Clipboard` class, such as the `DataChannel` action.  Please refer to the documentation for the `Clipboard` class for more information.

To paste data from a clipboard into one of your objects, you need to scan the clipboard object's data store and load the data off the file system in order to retrieve it.  You may be 'selective' in the data that you retrieve from the clipboard, for instance, if the next clip is an image and your class only supports text data, you can ignore the image and extract the text data instead.  The documentation for the `Clipboard` class has more information on how to scan the data store.

## CopyData

`ERROR acActivate(Object, OBJECTID Dest)`

|Name|Type|Description|
|:-|:-|:-|
|Dest|OBJECTID|The unique ID of the destination object.|

The CopyData action is used to copy data between objects.  To execute the copy process, call the CopyData action on the source object, and set the Dest to  the object that you are copying the data to.  If the  source object does not recognise the destination object type, it will make calls to the [`Write`](#Write) action to copy the data across.  If it does understand the destination object type, it may make an 'intelligent' copy.  For instance, if you copy the data from one Bitmap to another Bitmap, the image data of the source will be drawn to the destination, thus avoiding a raw data copy.

Check the documentation for the source object's class if you need to be sure as to whether or not it features special functionality for the `CopyData` action.

### Implementation

The CopyData action is provided so that data in one object can be copied across to another.  This may or may not involve data conversion.  For example, copying data between files is a very straight forward process.  However, copying data between two Bitmap's would be more complicated, because we need to consider clipping and type conversion issues. Copying between different classes is also permitted, for example copying a Picture to a File could output the image as raw data.

If you wish to write your routine so that it only supports a limited number of object types, return `ERR_NoSupport` when you detect a destination object that does not belong to a supported class.  If you wish to support all object types, use the [`Write`](#Write) action to feed data to the destination object.

## DataChannel

```
ERROR acDataChannel(Object, OBJECTID Object, LONG Datatype, APTR Buffer, LONG Size)
ERROR acDataXML(Object, STRING Buffer)
ERROR acDataContent(Object, STRING Buffer)
ERROR acDataText(Object, STRING Buffer)
```

|Name|Type|Description|
|:-|:-|:-|
|Object|OBJECTID|Must refer to the unique ID of the object that you represent.  If you do not represent an object, set this parameter to the current task ID.|
|Datatype|DATA|The type of data being sent.|
|Buffer|APTR|The data that you are sending to the target object.|
|Size|LONG|The size of the buffered data must be specified here if making the `DataChannel` call via `ActionMsg()`.  Otherwise set this parameter to zero.|

The `DataChannel` action provides a simple  mechanism for sending "described data"  to objects.  Currently it can send text, keypresses, raw data, joyport instructions and XML information.  Sending information to an object is as simple as setting up the `DataChannel` parameter structure and calling the `DataChannel` action on the target object.  The target object  will analyse the information to see if it can support it, and if so, will process the data according to what is appropriate for the object's class.

The most commonly supported data type is `DATA_TEXT`, which is used for sending  text information.  Support for raw data, keyboard instructions, joyport instructions and XML data is included.  How you set up the parameter structure is dependent on what type of data you are sending to the target object, so we will briefly explain what each data type is for and how the parameter structure should be set up for them.

<!-- #### DATA_AUDIO -->

#### DATA_CONTENT

This is a special data type used by the `Document` class to pass XML content to embedded objects.  Although this duplicates the `DATA_XML` type, it may be desirable to parse such data differently to `DATA_XML` due to nature of the content.

<!-- #### DATA_DEVICE -->

#### DATA_FILE

This format is used to declare file paths that contain data intended to be transferred between objects.  It is frequently used to speed up data transfers where loading file data into a buffer and passing it through the data channel system would be cumbersome.

#### DATA_RAW

Sending raw data to an object is the data channel's equivalent of calling the [`Write`](#Write) action.  To send raw data, set the Size to the byte length of the data and the TotalEntries parameter to 1.

#### DATA_RECEIPT

In response to a `DATA_REQUEST` from an object, a `RECEIPT` will be sent to the requesting object via the data channel system.  The receipt will contain a null-terminated XML string with the data that has been requested.  Please refer to the documentation for the DragDrop action for further information.

<!-- #### DATA_RECORD -->

#### DATA_REQUEST

The `REQUEST` data type is primarily designed for drag and drop operations, but theoretically can be used for any type of data transfer between objects where uniquely numbered items may be prevalent.  A data request is made to another object by passing it a unique item ID and indicating up to 3 types of supported data formats that would be accepted from the source.  The structure for managing the request is configured as follows:

|Field|Type|Description|
|:-|:-|:-|
|Item|LONG|Item to retrieve from the source.|
|Preference|UBYTE [4]|Data preferences for the returned item(s).|

The data types indicated in the Preference field can be any of the pure data types supported by the `DataChannel` action, for example `DATA_TEXT` or `DATA_XML`.  Any unused elements of the Preference array must be driven to zero, including the 4th.

#### DATA_TEXT

Use the text data type when you are sending printable text to an object.  This is one of the easier types to set-up - simply set the Buffer parameter to point to the text, set the Size to the total length of the buffer, and the TotalEntries parameter to 1.  The text data that is being sent to the object should not include any zero byte values.

#### DATA_XML

The XML data type has the same attributes as the `DATA_TEXT` type, except it represents text that has been structured using XML formatting.  How the information is interpreted by the object receiving the data is dependent on  how that class has been  designed to process XML information.  It is recommended that you check the class' documentation to see if and in what way XML data is supported.

### Implementation

The DataChannel action is available for classes that need to have an open port for receiving various types of data from other objects.  It can be extremely useful in cases where you want your class to be able to receive miscellaneous commands or formatted information for internal processing.  For example, the Keyboard class supports the DataChannel action so that it can receive virtual keypresses from software, rather than being restricted to hardware input.

The DataChannel action is closely linked to the `SubscribeChannel()` and `UnsubscribeChannel()` functions.  If you want to set up an object so that it can receive data from a remote object, then you must first subscribe to it with the SubscribeChannel() function. The remote object will then start sending information through to the DataChannel action, which you can intercept with your support routine.  When you no longer want to receive data, the channel can be closed with a call to `UnsubscribeChannel()`.

Descriptions of the data formats that can be sent through this action are described in the DataChannel section of the Action User Guide.

## Custom

`ERROR acCustom(Object, LONG Number, STRING String)`

|Name|Type|Description|
|:-|:-|:-|
|Number|LONG|A numeric ID that has meaning to the support code can be set here.|
|String|STRING|A custom string that has meaning to the support code can be set here.|

The Custom action is provided to simplify the passing of custom messages through the action system.  Calls to the Custom action need to be monitored by a listener that checks the Number and String values for a meaningful message.  If no listener has subscribed to the Custom action then no activity will occur (classes do not apply any support of their own to this action).

In summary, through the use of the Custom action you can effectively add actions to your program in a way that is meaningful to specific objects.  For more information on how to listen to an action, refer to the Action class' monitoring capabilities or read the documentation to the `SubscribeAction()` function.

### Implementation

It is recommended that no class should support the Custom action directly as its purpose is undefined (we would suggest that you create a new method or field rather than support this action).

## Deactivate

`ERROR acDeactivate(Object)`

Deactivating an object that has recently been activated through the [`Activate`](#Activate) action will cause it to halt the execution of its native activity.  If the object is not performing any activity, then this action will do nothing.

### Implementation

If your class supports the `Activate` action then you may also want to write support code to deactivate an object.  In most cases this only applies to objects that support background processing.  For example, after activating a Sound object an audio sample will play in the background.  Because the `Sound` class supports the Deactivate action, it is possible for a program to cut the audio short whenever it wants to.

## Disable

`ERROR acDisable(Object)`

The Disable action is used to put an object into a state where it can no longer respond adequately to outside interaction.  It is typically used to temporarily "turn off" objects in the interface.  For instance, disabling a Surface object will cause it to drop user events coming from mouse clicks and pointer movement.  An object will remain in a disabled state until you enable it again with the [`Enable`](#Enable) action.

Multiple calls to the Disable action will not nest unless the documentation for the object's class states otherwise.

### Implementation

The Disable action is provided for the purposes of disabling the interactive elements of an object.  It is typically supported by classes that have an impact on the creation of the graphical user interface, or those that have a close proximity to the actions performed by the user.

You need to make a judgment as to what support areas will be deactivated when a Disable call is made to one of your objects.  Generally you should not deactivate all areas of an object as the point is not to render it useless. Only the interactive elements of the object should be disabled (your interpretation of what is interactive will depend on the type of class being developed).

If necessary you can write your own code to nest any multiple calls to the Disable action, although this would be considered to be the exception to the rule.  If you are going to support nesting, you must document this fact in the documentation for your class.

Support for the Disable action should also be matched with support for the Enable action.  This will allow your disabled objects to return to a normal state, as disablement is usually only a temporary measure.

## DragDrop

`ERROR acDragDrop(Object, OBJECTID Source, LONG Item, LONG Datatype)`

|Name|Type|Description|
|:-|:-|:-|
|Source|OBJECTID|Refers to the object containing the source data.|
|Item|LONG|An item ID, relevant to the source object.|
|Datatype|LONG|The type of data represented by the source item.|

The `DragDrop` action provides the core functionality of a universal drag and drop system.  The process of drag and drop works as follows:

1. The user initiates a drag and drop operation by clicking and holding the mouse button on an interface item.
2. An object that owns that item will be monitoring the surface containing the item for `UserClick` and `UserMovement` actions.
3. On detecting the initial stages of the drag and drop operation, the object will create a new surface with the `COMPOSITE` and `STICK_TO_FRONT` flags set to represent the dragged items graphically.  The `StartCursorDrag()` function in the Display module is then called to link this surface to the mouse pointer.  No further action needs to be taken until the mouse button is released.

When the item is dropped by releasing the mouse button over a surface, the following occurs:

1. The mouse pointer will hide the draggable surface that was attached to it.
2. The DragDrop action will be called on the surface that is under the pointer's hot spot.  The source, item number and datatype originally passed to `StartCursorDrag()` will be included in this action call.
3. If a listener is subscribed to the DragDrop action of the targeted surface, it will be able to respond to the drag and drop operation.  The listener will need to send a DATA_REQUEST via the [`DataChannel`](#DataChannel) action to the object that is referenced in the Source parameter.  The listener can indicate supported data types that it will accept from the source (see the DataChannel action for further information) and the Item number received from the DragDrop action.
4. The source object will respond by sending a DATA_RECEIPT message via the [`DataChannel`](#DataChannel) action.  This contains the item data in one of the requested formats.

Data for drag and drop activity is defined in XML format.  The following skeletal structure must be adhered to:

```
<receipt id="[SourceID]" totalitems="[Total]>
  ...list of items...
</receipt>
```

The official list of items that can be contained in the receipt are as follows:

#### `DATA_AUDIO: <audio path="[FilePath]" object="[SoundObject]"/>`

Either path or object may be set.  The object must belong to the `Sound` class.

#### `DATA_FILE: <file path="[FilePath]"/>`
#### `DATA_IMAGE: <audio path="[FilePath]" object="[Object]"/>`

Either path or object may be set.  The object must belong to either the `Picture` or `Bitmap` classes.

#### `DATA_RAW: <raw path="[FilePath]" object="[Object]"/>`

Either path or object may be set.  The object must support the Read action for reading the data.

#### `DATA_TEXT: <text>[UTF8Content]</text>`
#### `DATA_XML: <xml>[XMLContent]</xml>`

Custom data that does not fit the above formats is permitted, but must be declared with the 'custom:' prefix prior to the name of the element.

### Implementation

To support drag and drop, do not write a routine specifically targeting the DragDrop action.  Instead, use SubscribeAction() to listen to the DragDrop action of the surface that is used by your object.  In response to the receipt of a DragDrop action you should send a DATA_REQUEST (via data channels) to the indicated Source object.  The rest of your support code for drag and drop will need to be written in your [`DataChannel`](#DataChannel) support routine.

## Draw

`ERROR acDrawArea(Object, LONG X, LONG Y, LONG Width, LONG Height)`
`ERROR acDraw(Object)`

|Name|Type|Description|
|:-|:-|:-|
|X|LONG|The horizontal coordinate of the region to be drawn.|
|Y|LONG|The vertical coordinate of the region to be drawn.|
|Width|LONG|The width of the region to be drawn.|
|Height|LONG|The height of the region to be drawn.|

This action will draw an object's graphic, either to the video display or to a virtual drawing space, according to the object type and your specifications.  If the object is not linked to a drawable area, or if the object belongs to a non-graphical class,   calling this action will usually have no effect and an error code will be returned.

The dimension parameters specify the size of the region that you want to draw.  If you wish, you may choose not to supply these parameters if the entire region of the object should be drawn.

To draw graphics, the Draw action is usually called on Surface objects to update the video display.  Refer to the `Surface` class for more information on interface-based drawing.  For information on drawing primitive graphics to drawable areas, refer to the `Bitmap` class.

### Implementation

The Draw action is provided for classes that need graphical support.  A programmer will typically set up an object so that it can be drawn according to your specifications, then call the Draw action with the expectation that the object will be drawn to a graphical object (such as a Bitmap).  The exact technical details of the process are for you to define.

The dimension parameters are provided so that the programmer can declare the precise region that needs to be drawn.  Your support of these parameters is entirely optional, so if they are not appropriate for your class, just ignore them.

Note that if you are writing a GUI based class then you will probably want to use an action subscription to listen to Draw action activity, rather than supporting the Draw action directly.  This is best observed by looking at the source code to one of the existing graphical classes.

## Enable

`ERROR acEnable(Object)`

The Enable action is provided for the purposes of reactivating objects that have been disabled with the [`Disable`](#Disable) action.  When an object is enabled, all the changes caused by disablement are undone.

### Implementation

The Enable action must be supported in situations where you have decided to include support for the `Disable` action in your class.  The code that you write for this action must be able to undo all the changes made in your support for the Disable action.  If your `Disable` code includes support for nesting then you will also need to take this into consideration.

If a call is made to this action on an object which is not disabled, you should do nothing apart from returning `ERR_Okay` to indicate that the object is already enabled.

## Flush

`ERROR acFlush(Object)`

This action will flush all buffered data from an object. Flushing can be useful when applied to I/O based objects  that  buffer data to speed up processing times. As a result of flushing,  unwritten data will either be dumped to its  physical location or  related output device, depending on the object specifications.

Note that any object using a buffering technique will automatically flush its data when you [`Free`](#Free) it.

### Implementation

Flush is a useful action for buffered objects such as files.  The concept of buffering is often used to speed up data processing, for example reading and writing to memory is a lot faster than to a hard drive or floppy disk.  However, it can sometimes be important for the physical data to represent the data as if it were not buffered.  By supporting the Flush action, you can ensure that this is possible if your class buffers information.

When Flush is called on one of your objects, you will be expected to dump all of the buffered data to its 'physical' location, then you should clear your buffer of its contents.

## Focus

`ERROR acFocus(Object)`

The Focus action is primarily used within the UI for focussing on areas of the graphical user interface.  Objects supporting the Focus action are typically members of the Drawable category,  of which only the `Surface` class currently qualifies.

When a drawable object receives the focus it will usually do very little, but external objects that are listening for focus activity will respond to the change accordingly.  For instance, input based objects within surface areas often listen to Focus activity so that they know when to start responding to  keyboard input.

### Implementation

This action is usually called on drawable objects (e.g. Surface objects) when the user interacts with them.  Your class should only support this action if it is used in an area that is in close proximity to the user's actions.

If your class requires notification when a drawable object has received the focus, do not write support for the `Focus` action.  You should instead use the `SubscribeAction()` function to listen to the Focus action of the drawable object that you are interested in.

If your class needs to be informed when one of its objects has lost the focus, you will need to support the [`LostFocus`](#LostFocus) action.

## Free

`ERROR acFree(Object)`

After you have finished working with an object, you will need to free it from the system to stop its use of memory and other resources. If the object has one or more child objects attached to it, they will also be removed as a result of calling this action.  Once the object has been freed from the system, you should proceed to drive  all unique ID or pointer variables  that reference the object to `NULL`, in order to prevent subtle bugs  from appearing in your program.

It is important to note  that if you have an exclusive lock on the object at the time of calling the `Free` action,  the object will only be marked for deletion.  This means that the object will continue to remain in memory until the last lock is removed.

### Implementation

This function is called whenever the programmer wants to free one of your objects from the system.  If you have written a base class, you must undo all of the allocations that belong to the object at the time of its destruction.  If you have written a sub-class, you only need to support this action if your code makes extra allocations on top of those made by the base class.

To prevent allocations between a base class and sub-class from being confused, if you free any fields make sure that you drive them to `NULL` afterwards.  Remember that if your sub-class requires its own private data fields, there is a MID_ChildPrivate field for this purpose in every objects' Stats structure.

## FreeWarning <!-- Private -->

Used for receiving an early warning before an object is freed.

### Implementation

This action can be useful in rare circumstances where you might want to prevent an object from being freed from the system.  Usually when an object has the Free action called upon it then the situation is terminal, but you can circumvent this by creating a FreeWarning support routine.

If you support the FreeWarning action then the termination process will call your routine to check if it is possible to free the object.  If you return an error code of `ERR_InUse`, then the object's termination will be aborted.  Any other error code that you return will cause the object to be removed as normal.

## GetVar

`ERROR acGetVar(Object, STRING Field, STRING Buffer, LONG Size)`

|Name|Type|Description|
|:-|:-|:-|
|Field|STRING|The name of the field value that is to be obtained.|
|Buffer|STRING|Pointer to a buffer space large enough to hold the retrieved value.|
|Size|LONG|Indicates the byte size of the Buffer.|

The GetVar action is used to retrieve object fields that are not officially listed as part of an object's structure.  Generally the objects that are created by the Core will have all of their fields defined by the class specification that they originate from, allowing you to access them through `GetField()` and `SetField()` functionality.  However,  there are cases where  dynamic field manipulation is required, and this is what both the `GetVar` and [`SetVar`](#SetVar) actions are for.

Unless an object has specially documented behaviour for `GetVar` support, this action is only able to retrieve fields that have previously been set through a call to [`SetVar`](#SetVar).  Variable fields are always handled as strings for ease of use, so if you need to store integers or floating point numbers you will need to convert them to and from their equivalent string values (the Strings module provides various functions for this purpose).

To retrieve a variable field, set the `Field`, then the `Buffer` parameter to point to an area of reserved space that is large enough to hold the string that you expect to receive.  The `Size` parameter must be set to the total size of the provided buffer in order to prevent an overflow from occurring.

If the requested field does not exist, the `ERR_UnsupportedField` error code will usually be returned from the object's class.

### Implementation

If your class design allows for variable fields then you will need to support this action.  A 'variable field' is a field that is not officially listed as part of an object's structure.  This provides a great way of being able to store miscellaneous data through the standard field mechanisms, or for supporting special field descriptors.  The GetVar action is specifically used for the retrieval of variable field data, while the SetVar action is used for creating and setting variable fields.

If this action is called then you will be provided with information on the field name and a string Buffer that you need to write the data to.  The Size parameter defines the length of the Buffer - you must be careful not to write out more data than the Buffer can hold or you can crash the process.  If you do not have any record of the specified Field, return an error code of `ERR_UnsupportedField`. Otherwise, write the field data to the buffer and return `ERR_Okay`.  If there is not enough buffer space to write out the value, just make do with the space that is available and return `ERR_Okay` anyway (if necessary, you can print a warning to the debugger).

Please note that if you support this action then it is recommended that you provide a reasonable amount of documentation so that the developer knows just how your class supports variable fields.

## Hide

`ERROR acHide(Object)`

Hiding is an action that is used to remove objects from the sight of the user. Examples of this include hiding Screen and File objects. After you have hidden an object, call the [`Show`](#Show) action if you need to make it visible again.

### Implementation

If your class is designed to create objects that are 'visible' to the user (for example, a GUI class) then you may also want to provide a way to make it invisible.  You can do this by providing support for the Hide action.  It is recommended that you also support the Show action so that it is possible to make a hidden object visible again.

## Init

`ERROR acInit(Object)`

This action  initialises objects so that they can be used for their intended purpose. The process of initialisation is   compulsory, and  _you may not use any other actions on an object until it has been initialised_.  Exceptions to this rule only apply to the [`Free`](#Free), [`GetVar`](#GetVar) and [`SetVar`](#SetVar) actions.

If the initialisation of an object fails due to a support problem (for example, if you ask a Picture object to load a JPEG file when it only supports IFF), the Init action will look for a sub-class that can handle the data. If a sub-class that can provide ample support exists, a partial transfer of ownership will occur and the object's management will be shared between both the base class and the sub-class.

If an object does not support the data or specifications that have been set for it,  an error code of `ERR_NoSupport` will be returned to indicate that the base class does not support the object data.

### Implementation

This action is called when a program initialises an object that belongs to your class.  The purpose of this action is to prepare the object for the necessary handling for other actions such as `Draw`, `Activate`, `Show` etc.

If your class is data-centric, then in cases where you cannot handle the data (e.g. an IFF class tries to interpret a JPEG file) then your routine must undo any changes it has made to the object's structure.  You must then return an error code of `ERR_NoSupport`. This will cause the initialisation management routine to look for a sub-class that can support the object correctly.  If the object was recognised but initialisation fails due to a system  error or similar, then any error-code can be returned (except for `ERR_NoSupport` and `ERR_Okay`). This will cause the initialisation action to fail immediately and return to the program.

It is highly recommended that before proceeding with full initialisation of an object, you always check the data sources and ensure that you understand them. If you check the data near the middle or end of your routine, you may make things difficult to undo if you find that you need to return `ERR_NoSupport`.

You must never free your object while inside the initialisation routine. If your routine fails then the object will be freed at a time when it is appropriate to do so.

## Lock

`ERROR acLock(Object)`

The Lock action can be used on an object when you don't want it to be physically moved or deleted for a short period of time.  The most common example of locking under any system is in the file system. For instance, locking a file prevents it from being deleted or moved to a new location, which is useful if you want it to stay in one place while you are reading or writing to it.

The original and any subsequent calls to  Lock must be matched with  calls to the [`Unlock`](#Unlock) action, because locks will nest.  Once all locks have been removed,  the ability to physically manipulate the object  becomes available again.  The following conditions apply to locking behaviour:

* Other tasks _may_ be able to gain limited access to the object's data after you have locked it (e.g. locking a file may prevent writing, but other tasks could still read the file). The object you are attempting to lock should have specific documentation on this. If it doesn't, work on  the assumption that other tasks will have some limited access to the object's data.
* The object will be fixed in place and cannot be moved or deleted, even by your own task, until it is unlocked.
* If you [`Free`](#Free) a locked object, its class will  automatically reverse all locks that exist at the time of termination.

Please be aware that locking an object and gaining exclusive access to an object are not the same thing.  To clarify, the `AccessObject()` function is used to gain exclusive, temporary access to the use of an object.  On the other hand, an object's locking behaviour is always defined by the controlling class,  which does not affect access to the object itself, although it can affect access to the physical data or equivalent representation of the object.

### Implementation

Locking is provided for developers that want to prevent objects from physically moving position (e.g. files and directories) and prevents tasks from performing certain actions and changes to an object. Locks can either be shared or exclusive to tasks, depending on what is suitable for the object.

As a result of locking, the object will be fixed in place and cannot be moved or deleted, even by the task that holds the lock, until the object is unlocked with the Unlock action.  As the class programmer, you have a responsibility to enforce  your own rules to support locks.  Feel free to place other restrictions on the object where appropriate.

It is extremely important that you document the behaviour of locking for your particular object. The issue of shared/exclusive locking on public objects is an important issue for you to consider.

You must also support the [`Unlock`](#Unlock) action, this is the only way that you can receive information on the unlocking of an object.

## LostFocus <!-- Private -->

This is an internal action managed by the `Surface` class.

### Implementation

This action is usually called on drawable objects (e.g. Surface objects) when the user stops interacting with them and takes an interest in other objects.  Your class should only support this action if it is used in an area that is in close proximity to the user's actions.

If your class requires notification when a drawable object has lost the focus, do not write support for the LostFocus action.  You should instead use the `SubscribeAction()` function to listen to the LostFocus action of the drawable object that you are interested in.

## Move

`ERROR acMove(Object, DOUBLE DeltaX, DOUBLE DeltaY, DOUBLE DeltaZ)`

|Name|Type|Description|
|:-|:-|:-|
|DeltaX|DOUBLE|The amount of units  to move along the horizontal axis.|
|DeltaY|DOUBLE|The amount of units to move along the vertical axis.|
|DeltaZ|DOUBLE|The amount of units to move along the Z axis.|

The Move action is  provided to move graphical objects to new coordinates within drawable areas.  The result of moving an object is determined by the object's current coordinates in combination with the unit changes that you want to apply.  For instance, if the object is at position (43x, 95y) and you apply movement parameters of (-3x, 2y, 0) then the object will be moved to position (40x, 97y).  If you need to know the current coordinates of an object in order to move it to a specific location, read its X and Y fields to determine its current position.

Please note that while most graphical objects will support the ability to be moved on the X and Y axis, the DeltaZ parameter is ignored unless the object supports 3 dimensional space.

### Implementation

If your class supports a coordinate system (this is typically the case for all graphical classes) then you should support the Move action.  Movement originating from this action is relevant to the current position of the object, rather than being based on absolute coordinates.  If for example a program wishes to move your object 5 units to the left, it will set the DeltaX parameter to -5 and the other parameters to zero.

If there is a limit as to how far an object can move in any direction, you can limit its movement by reducing the number of units if they would place the object in an out-of-bounds position.  For example, if an object is at position (15,18) and a program wants to move it 40 units upwards, you could reduce that value to 18 units if you wanted to prevent the object moving into negative space.  You should still return an error code of `ERR_Okay` in such a case.

In conjunction with your support of the Move action, your class definition should define X and Y fields if it is 2-dimensional and a Z field if it is 3-dimensional.  If you do not support these standard fields then it will be difficult for a program to determine the position of your objects.

## MoveToBack

`ERROR acMoveToBack(Object)`

The MoveToBack and MoveToFront actions are used for shuffling objects to the back or front of their containers. Generally this is applied to graphical classes, but  other class types can support these actions for  more obscure purposes  (sorting for example).

In some instances it may not be possible for an object to be moved completely to the front or back, in which case the object can only move as close to the requested position as possible.  This situation will often occur when  groups of  objects are locked at specific positions, preventing others from getting ahead of them.

### Implementation

In many instances where displayable objects are on screen, the graphics will inevitably overlap each other.  If you support the MoveToBack and MoveToFront actions, you can provide the developer with some assistance in the arrangement of an object in relation to other objects.

If your class supports the Lock action, it may be best for a locked object to hold its position when the MoveToBack action is called.  Whether you decide to do this or not is up to you, so document the class' behaviour in this area.

## MoveToFront

`ERROR acMoveToFront(Object)`

The MoveToBack and MoveToFront actions are used for shuffling objects to the back or front of their containers. Generally this is applied to graphical classes, but  other class types can support these actions for  more obscure purposes  (sorting for example).

In some instances it may not be possible for an object to be moved completely to the front or back, in which case the object can only move as close to the requested position as possible.  This situation will often occur when  groups of  objects are locked at specific positions, preventing others from getting ahead of them.

### Implementation

In many instances where displayable objects are on screen, the graphics will inevitably overlap each other.  If you support the `MoveToBack` and `MoveToFront` actions, you can provide the developer with some assistance in the arrangement of an object in relation to other objects.

If your class supports the `Lock` action, it may be best for a locked object to hold its position when the MoveToFront action is called.  Whether you decide to do this or not is up to you, so document the class' behaviour in this area.

## MoveToPoint

`ERROR acMoveToPoint(Object, DOUBLE X, DOUBLE Y, DOUBLE Z, MTF Flags)`

|Name|Type|Description|
|:-|:-|:-|
|X|DOUBLE|The horizontal coordinate to move the object to.|
|Y|DOUBLE|The vertical coordinate to move the object to.|
|Z|DOUBLE|The depth position to move the object to.|
|Flags|MTF|Flags that indicate the parameters that you have specified.  (`MTF_X`, `MTF_Y` and `MTF_Z` respectively).|

The MoveToPoint action is provided to move graphical objects to new coordinates within drawable areas.  The shift to that position is immediate, but may be subject to certain conditions - for instance it may not be possible to move to negative coordinates.  Limitations may be imposed depending on the circumstances and are subject to class specifications.  An Okay error code will be returned irrespective of whether or not movement to the requested location was succesful.  If you need to determine the coordinates of the object after calling for a move, read the `X` and `Y` fields to determine the current position of the object.

You are required to set the `MTF_X`, `MTF_Y` and/or `MTF_Z` flags according to the parameters that you have specified.  This feature allows you to move the object to a specific horizontal coordinate without altering the vertical position, for example.

## NewChild <!-- Private -->

|Name|Type|Description|
|:-|:-|:-|
|NewChild|OBJECTID|Indicates the unique ID of the new child.|

Used by classes that need to be alerted when an object receives a new child.

### Implementation

If you need to be aware of occasions where an object has inherited a new child object from the `SetOwner()` function, you should support the NewChild action.  By supporting this action you can respond to the arrival of new children, as well as preventing objects from forming direct attachments if they do not meet your criteria (simply by returning an error code).

In some rare circumstances it may be necessary for a new child to be automatically 'passed through' to another object that would be better suited as an owner.  If you want to do this, your support routine should call the SetOwner() function to pass the child through to another object, then you should return an `ERR_OwnerPassThrough` error code to indicate that a pass-through has occurred.  Any other error code will be interpreted as failure, which would cause the process to abort.

## NewOwner

Called when the owner of an object is about to change.

|Name|Type|Description|
|:-|:-|:-|
|NewOwner|OBJECTID|The unique ID of the new owner.|
|Class|CLASSID|The class ID of the new owner.|

### Implementation

If you need to be aware of occasions where a program is changing the owner of an object with the `SetOwner()` function, you should support the NewOwner action.  This will allow you to respond to the alteration of an object's owner as you see fit.

The error code that you return will not have an impact on the `SetOwner()` process.

## NewObject <!-- Private -->

Called when a new object has been created from a base class.

### Implementation

This action is called whenever a new instance of an object belonging to your class has been created.  The routine that you place here should be fairly simple as the object kernel will take care of the creation process - all you need to do is take care of any extra resource allocations.  Some classes also like to write default values to their objects as a pre-initialisation process.

If you return an error code then the object creation process will fail.

## Query

`ERROR acQuery(Object)`

Calling the Query action will update the target object so that it reflects all changes in status  since the last Query or [`Init`](#Init) call.  Querying is typically used  to get information on  object data and for analysing objects that have constant status updates originating from an external source.

It is recommended that you check the documentation for the target object before calling the Query action, as there is no clear-cut procedure for classes to follow in supporting this action.

### Implementation

Query is a commonly supported action that programs can use to get updated information on an object.  It is commonly supported by data-centric objects as well as objects that support dynamic hardware values originating from devices such as keyboards and joyports.  If you want to support the Query action, then you will need to decide what fields you are going to update in your support routine, then document this behaviour accordingly.

## Read

`ERROR acRead(Object, APTR Buffer, LONG Length, LONG *Result)`

|Name|Type|Description|
|:-|:-|:-|
|Buffer|APTR|Points a buffer that will receive the data.|
|Length|LONG|The total number of bytes to read from the object.  This value cannot exceed the size of the Buffer.|
|Result|LONG|The Read action will write this parameter with the total number of bytes read into the Buffer.|

Use the `Read` action to read data from an object and into a supplied memory buffer.  While the most obvious use for this action is in file I/O, it can be supported by any class that can store data or retrieve it from an external source.

Making a `Read` call will result in the object reading the total amount of bytes defined by `Length`,  into the  memory area pointed to by the Buffer parameter. If positioning is supported,  the object will start reading from the point defined  in its `Position` field. The Position field will be incremented by the amount of bytes read  if the call succeeds.  This means that further calls to Read will  begin from the  position set by the last `Read` call.  If you need to alter the current data position of an object, make a call to the [`Seek`](#Seek) action.

If the Length exceeds the total amount of data left in the object, the `Read` action will only read as many bytes as there are left in the object. If you want to know how many bytes are left to read, get the `Position` and `Size` field values from the object and subtract the `Position` from the `Size` to get the amount of bytes left.

Make sure that the `Length` value that you specify is not larger than the size of your `Buffer`, or an overflow will occur that could potentially crash your program.

The `Result` parameter will be updated to reflect the total  amount of data that was read into the supplied `Buffer`.   If an error occurred, or if no data is left to read, the Result parameter will be set to zero.

### Implementation

The `Read` action was initially provided in order to support reading and writing data to Files.  Despite this intention, a class which supports a data storage area should support the Read action for managing raw data.

The `Buffer` parameter points directly to the area that will receive data from your Object.  The Length will indicate the amount of bytes that a program wants to retrieve from your object.  If the Length is larger than the amount of data that is actually available, just write out the maximum amount of bytes that are in the object.

Your class should support a `Position` field in its structure to indicate the byte position from which the Read action will start reading data. After the read operation, you must increment the `Position` field by the amount of bytes that were read from the object's data store.  This will provide the developer with more versatility when it comes to reading and writing data.  You should also consider supporting the [`Seek`](#Seek) action to manipulate the Position field.

Before returning, your support routine must set the Result parameter to indicate the total amount of bytes that were read from the object.  If no bytes were read, you should still return `ERR_Okay` but make sure that the `Result` is set to zero.

## Redimension

`ERROR acRedimension(Object, DOUBLE X, DOUBLE Y, DOUBLE Z, DOUBLE Width, DOUBLE Height, DOUBLE Depth)`

|Name|Type|Description|
|:-|:-|:-|
|X|DOUBLE|The new horizontal coordinate to apply to the target object.|
|Y|DOUBLE|The new vertical coordinate to apply to the target object.|
|Z|DOUBLE|The new Z coordinate (or scale factor) to apply to the target object.|
|Width|DOUBLE|The new width.|
|Height|DOUBLE|The new height.|
|Depth|DOUBLE|The new depth.|

Use `Redimension` to reposition and resize an object in a single action call.  This is considered to be more optimal than moving and resizing an object with sequential calls to the Move and Resize actions.  By default, the target object will be redrawn automatically as a result of calling this action.

If the target object contains other drawable objects, they will often respond by adjusting their dimensions to the new size.  The exact result will depend on what children are contained by the target object  and how they are programmed.

If you need to resize only one area dimension (for example if you want to resize the `Width` and leave the `Depth` and `Height` "as is"),  set the other parameters to zero.  The `Depth` parameter is typically used for objects supporting a Z-order or Z-axis - set it to zero if not applicable.  If the `Z` coordinate represents a scale factor, a setting of `1.0` would represent the normal size of the target object.

## Redo

`ERROR acRedo(Object)`

Calling Redo will reverse previous calls to the [`Undo`](#Undo) action.  This action can be called once for every previous call to Undo.  If there is nothing to undo, `ERR_NothingDone` will be returned.

## Refresh

`ERROR acRefresh(Object)`

Some classes support the `Refresh` action if their objects represent external data sources.  For example, the FileView class represents a view of the file system, which is external to a FileView object.  If the file system changes, manually refreshing the FileView will update it to reflect those changes.

If a Refresh action fails, the object should remain in its original state unless the documentation for the object class states otherwise.

### Implementation

If your class represents a view of an 'external' data source, you may need to support the Refresh action.  The purpose of a refresh is to re-read the origins of an object's data and then update the object to reflect any differences between the object and its data source.

If your support code fails, it is recommended that you leave the object in its original state when returning a fail code.

## Rename

`ERROR acRename(Object, STRING Name)`

|Name|Type|Description|
|:-|:-|:-|
|Name|STRING|The new name for the object.|

Objects that support naming conventions will typically support renaming through the Rename action.   The `File` class is a typical example of a class that provides this kind of support.  Although Rename does not impose limits on the length of the supplied name, you should read the object's documentation for what limits might be imposed.

### Implementation

If your class supports naming (e.g. for the purpose of representing a data location such as a file name) then you may want to support the Rename action.  How you support this action is entirely dependent on the focus of the class, as this action does not require you to adhere to any restrictions.  If there is a limit on the amount of characters that are supported by your routine, you should document this fact in the class manual.

Please note that an internal name as defined by your class is not the same as a public object name, as defined by the `SetName()` function.

## Reset

`ERROR acReset(Object)`

This action will reset an object to a state that is similar to when the object was first initialised. The resulting  behaviour depends greatly on the object that you are trying to reset, but as a rule, object data will not be destroyed as a result of calling this action (the [`Clear`](#Clear) action is typically used for this purpose). A common response to resetting is to [`Seek`](#Seek) back to a position of zero, stop any currently running activity, then reset the object state back to normal.

Resetting an object  is not the same as using the [`Flush`](#Flush) action.   Some objects will flush themselves automatically on receiving a Reset action, others may not. It depends on the circumstances, but if you want the data flushed then use the [`Flush`](#Flush) action instead.

### Implementation

The most common reason for supporting the Reset action is to allow an object to get itself back to a refreshed state, similar to when the object was first initialised.  Examples could be resetting a file position back to the beginning, or restarting a running procedure from scratch.  It is recommended that you do not actually destroy any data in your Reset support routine, although you may manipulate it as much as necessary.

## Resize

`ERROR acResize(Object, DOUBLE Width, DOUBLE Height, DOUBLE Depth)`

|Name|Type|Description|
|:-|:-|:-|
|Width|DOUBLE|The new width for the object.|
|Height|DOUBLE|The new height for the object.|
|Depth|DOUBLE|The new depth for the object.|

The Resize action is used to alter the width, height and depth of an object with a single action call.  Resizing is commonly used in the UI for manipulating  drawable areas that represent gadgets like windows, buttons and scrollbars.  This means that it is typically applied to Surface objects, but it can also be useful for quickly adjusting the dimensions of graphical objects  like boxes and ellipses.

If a resized object contains other drawable objects, they will often respond to the resize by adjusting their dimensions to the new size.  The exact result will depend on what children are contained by the target object  and how you have programmed them.

If you only want to resize a particular dimension (for example if you want to resize the Width and leave the Depth and Height "as is"),  set the other parameters to zero.  The Depth parameter is only used for 3-Dimensional objects - set it to zero if you know that the object is represented in 2D only.

### Implementation

If a class is designed to represent a 2-dimensional or 3-dimensional space then it should support the Resize action if that space is intended to be adjustable.  In conjunction with this action the class must support Width and Height fields, as well as a Depth field if the object is 3-dimensional. After a successful resize has taken place, these fields must be updated to reflect the object's new dimensions.

If the developer only wants to resize a particular dimension such as the Width, then only the Width parameter will be set and the others will be driven to zero.

## SaveImage

`ERROR acSaveImage(Object, OBJECTID Dest)`

|Name|Type|Description|
|:-|:-|:-|
|Dest|OBJECTID|Must refer to an initialised object that the class should save the image data to.|

The SaveImage action is used to save the visual representation of an object to a storage object of your choosing.    The image will be saved in a file format that can be reloaded using the `Picture` class.  In most cases the object that you specify in the `Dest` parameter should  be a File object, although you can use any object type that you wish if its class supports the [`Write`](#Write) action and the concept of data storage.

In some cases, the SaveImage and [`SaveToObject`](#SaveToObject) actions will both save image information (for example the `Picture` and `Bitmap` classes will do this) but objects that can be represented as an image and in a native data format will make a clear distinction between the two.

### Implementation

This action is provided for classes that wish to make a distinction between the image of an object and the data of an object.  For instance, saving a GUI object could store information on the object's construction, while saving its image would store the object as a graphic (like a camera snapshot).

When supporting this action you should store the image using the `Picture` or `Bitmap` class so that the data can be saved in the user's preferred format. Otherwise, you should [`Write`](#Write) the image to the Destination using a widely recognised image format.

## SaveSettings

`ERROR acSaveSettings(Object)`

The SaveSettings action exists to simplify the saving of configuration information to a default file path.  In some classes it can also save altered object data back to its origin file.

## SaveToObject

`ERROR acSaveToObject(Object, OBJECTID Dest)`

|Name|Type|Description|
|:-|:-|:-|
|Dest|OBJECTID|Must refer to an initialised object that the class should save data to.|

This action will save an object's data to a storage object of your choosing.  The data will be saved in a file format that can be re-loaded at a later time using the object's documented mechanism for loading data.  In most cases the object that you specify in the DestID parameter should  be a File object, although you can use any object type that you wish if its class supports the [`Write`](#Write) action and the concept of data storage.

### Implementation

By supporting the SaveToObject action, you can make it possible to save an object's data to a File or other data storage object. This action is considered to be extremely important in creating functional data-centric objects based on pictures, sounds, documents and so forth.

When your SaveToObject support routine is called, you will be sent a Destination object which is initialised and is supportive of Write calls.  All you are required to do is Write your data to the given object.  You must save your file information in a format that is recognised by your class, so that it can be loaded back at a later time.

## Scroll

`ERROR acScroll(Object, DOUBLE DeltaX, DOUBLE DeltaY, DOUBLE DeltaZ)`

|Name|Type|Description|
|:-|:-|:-|
|DeltaX|DOUBLE|The amount of units to scroll along the horizontal axis.|
|DeltaY|DOUBLE|The amount of units to scroll along the vertical axis.|
|DeltaZ|DOUBLE|The amount of units to scroll along the Z axis.|

The Scroll action is used to scroll the graphical contents of drawable objects.  Simply provide the necessary values to indicate the shift in direction and apply the action to the target object to scroll its contents.

Sending a Scroll action to a drawable object will always succeed, because the object itself will not  respond to scrolling  activity.    However,   objects that are listening for scroll requests will detect the action call and respond accordingly.  The `Text` class is a good example of a class that has extensive support for scrolling activity.  Whether or not a foreign object succeeds in its  processing is not reflected in the returned error-code.

The  interpretation of the parameters that you supply are relative to the object you are scrolling.  In most cases the scroll direction will be measured in  pixels, but not always.  The documentation for the object you are trying to scroll will specify how it interprets the scrolling distance if it is not pixel based.

### Implementation

This action is typically supported by GUI components that have scrollable contents.  The coordinate parameters can be interpreted as you wish - usually in pixels, but the exact details are up to you.  Make sure that you document how coordinate alterations are interpreted by your class.

## ScrollToPoint

`ERROR acScrollToPoint(Object, DOUBLE X, DOUBLE Y, DOUBLE Z, LONG Flags)`

|Name|Type|Description|
|:-|:-|:-|
|X|DOUBLE|The horizontal coordinate to scroll to.|
|Y|DOUBLE|The vertical coordiante to scroll to.|
|Z|DOUBLE|The Z coordinate to scroll to (zoom factor).|
|Flags|STF|Accepts `STF_X`, `STF_Y` and `STF_Z` for determining which of the `X`, `Y` and `Z` parameters are defined.|

The `ScrollToPoint` action allows graphical objects to be scrolled to new coordinates within their viewing area.  The shift to the requested position is usually immediate and causes a redraw.  Scrolling may be subject to limitations, for instance, it may not be possible to scroll to coordinates that would place part of the object outside of the visible page space.  

The support routine can still succeed if it was not possible to scroll to the exact coordinates given, but to the nearest approximation.  If you need to determine the coordinates of the object after scrolling, read the `X` and `Y` fields to determine the current position of the object.

The coordinate values that you provide will almost always need to be equal or less than zero if the top-left origin of the object is `(0,0)`.

You are required to set the `STF_X`, `STF_Y` and/or `STF_Z` flags according to the parameters that you have specified.  This feature allows you to scroll the object along a single axis for example.

## Seek

```
ERROR acSeek(Object, DOUBLE Offset, LONG Position)
ERROR acSeekStart(Object, DOUBLE Offset)
ERROR acSeekEnd(Object, DOUBLE Offset)
ERROR acSeekCurrent(Object, DOUBLE Offset)
```

|Name|Type|Description|
|:-|:-|:-|
|Offset|DOUBLE|The  position that you want to seek to, relative to the `Position` parameter.|
|Position|POS|Either `POS_START`, `POS_CURRENT` or `POS_END`.|

The Seek action sets the read/write position for the target object.  This position is used by both the Read and Write actions as a place to start reading or writing.  In some cases it can also affect other areas of object behaviour, for instance seeking to a new position of an audio based object can affect the point at which it will play-back the audio.

The Position can be set to  `POS_START`, `POS_CURRENT` or `POS_END` to indicate the  relative start position. For example, +20 from `POS_CURRENT` is `20` bytes from the current position, while `-20` would be `20` bytes back from the current position.

You cannot seek beyond the 'end' of an object, nor can you seek  to a position less than zero.

To get the current position of an object, read its `Position` field.

### Implementation

If your object supports the `Read` and `Write` actions, you will most probably want to support Seek as well.  Seeking is used to position the 'read/write head' so that the next time some I/O occurs, it will start at the seeked position.

Your class is required to define a `Position` field that always reflects the current byte position in your object's data.  When the Seek action is called, the `Position` must be altered to reflect the absolute byte position that the program has seeked to.

When writing your support routine, you must write code for each of the three different modes - `POS_START`, `POS_CURRENT` and `POS_END`.  `POS_START` refers to the beginning of the data, POS_CURRENT refers to the current byte position and `POS_END` refers to the end of the data.  The Position parameter can be set to both negative and positive values when the `POS_CURRENT` mode is used, but in the `POS_START` and `POS_END` modes the sign of the Position is not relevant (for this reason, it is recommended that you ensure that the `Position` is interpreted as an absolute value that is offset in the appropriate direction according to the `Mode`).

Seeking beyond the boundaries of an object's data is not permitted.  In other words, the resulting byte position from a Seek action cannot be less than zero, and cannot be greater than the data size.  If the boundary will be broken, you should restrict the Position field to the appropriate boundary value.

## SelectArea

`ERROR acSelectArea(Object, DOUBLE X, DOUBLE Y, DOUBLE Width, DOUBLE Height)`

|Name|Type|Description|
|:-|:-|:-|
|X|DOUBLE|Horizontal coordinate of the target area.|
|Y|DOUBLE|Vertical coordinate of the target area.|
|Width|DOUBLE|Width of the target area.|
|Height|DOUBLE|Height of the target area.|

Selects a specific region within an object's graphical area

## SetVar

`ERROR acSetVar(Object, STRING Field, STRING Value)`

|Name|Type|Description|
|:-|:-|:-|
|Field|STRING|The name of the field that you want to set.|
|Value|STRING|The value that will be written to the variable field, specified in string format.|

The SetVar action is used to set object fields that are not officially listed as part of an object's structure.  Most class definitions will declare their supported fields, allowing you to access them through `GetField()`, `SetField()` and similar functions.  However,  there are cases where  dynamic field manipulation is required and this is catered for by [`GetVar`](#GetVar) and SetVar.

Variable fields are always handled in string format, so if you need to store integers or floating point numbers, you will need to convert the values to their equivalent string format first (the Strings module provides various functions for this purpose).

Please note that the SetVar action can only be used on objects that specifically offer support for variable fields.

### Implementation

If your class design allows for variable fields then you will need to support this action.  A 'variable field' is a field that is not officially listed as part of an object's structure.  This provides a way of being able to store miscellaneous data through the standard field mechanisms, or for supporting special field descriptors.  The `SetVar` action is specifically used for storing variable field names and data, while the `GetVar` action is used for retrieving variable field values.

If this action is called then you will be provided with information on the field name and a string `Value` that contains the field data.  Unless you are going to dynamically interpret the field value in your routine, you will have to store the field value in the object.  To do this you should come up with a simple mechanism to store multiple field names and values in a buffer that belongs to the object.  You should also develop your routine so that it checks whether or not a value for the `Field` already exists at the time of calling. If the `Field` exists, then your routine should delete the existing value and replace it with the new Value that has been provided.

Please note that if you support this action then it is recommended that you provide a reasonable amount of documentation so that the developer knows just how your class supports variable fields.

## Show

`ERROR acShow(Object)`

Calling this action will make the target object visible to the user.  If the object is represented visually then it will usually appear on the video display. Non-visual objects such as files may simply have a permission switch changed. If you show an object that is already visible, there will be no effect.

If you want to make the target object invisible, call the [`Hide`](#Hide) action.

### Implementation

If your class is designed to create objects that are 'visible' to the user (for example, a GUI class) then you may want to provide support for the `Show` and `Hide` actions to manage object visibility.  Generally you should automatically show an object to the user on its initialisation, but by supporting the Show and Hide actions you can provide the developer with a little extra flexibility in this area after initialisation has taken place.

## Sort

`ERROR acSort(Object)`

Objects that contain multiple items can be sorted with this action.  The sort will be in ascending order (A - Z or 0 - 9) unless the object is configured for a descending sort.  The sort will be based on the default value elected for the items - this will typically be an ID value if available, or the name of each item.

## Undo

`ERROR acUndo(Object)`

The Undo action reverses the last data process performed by the object.  Objects that support this action maintain an internal stack of all data operations that have been performed since the creation of the object (subject to undo buffer limits).  You may call Undo for as many operations as have been recorded on the stack.

There is no distinction between user and automated operations performed against the object's data - both are treated equally.

Some class types may need to be configured before they will initialise an undo buffer that can be utilised by this action.

## Unlock

`ERROR acUnlock(Object)`

The Unlock action complements the [`Lock`](#Lock) action in order to provide the necessary means for  releasing locks.   Once you have unlocked an object, all of the locking conditions placed on that object will be removed (although  locks will nest, so you will need to call Unlock for every Lock that is still waiting to be freed).

If you [`Free`](#Free) an object with locks that are still waiting to be unlocked, the object will automatically undo  [`Free`](#Free) action will automatically Unlock them for you.

### Implementation

This action serves as an accompanient to the Lock action.  It is not compulsory to support Unlock if you have written a Lock routine, but it would be an unusual case if you were not to write a support routine for this action.

What you do for your Unlock support is entirely up to you, so long as you do not allocate any resources in the routine.

## Write

`ERROR acWrite(Object, APTR Buffer, LONG Length, LONG Result)`

|Name|Type|Description|
|:-|:-|:-|
|Buffer|APTR|Points to a buffer containing the data that will be written to the object.|
|Length|LONG|The total amount of bytes to write to the object.|
|Result|LONG|The Write action will update this parameter with the total number of bytes written from the buffer.|

The `Write` action is used to write buffered data  directly to an object's data storage area.   Objects that support the `Write` action are typically developed to provide data storage or data output services.  This normally involves use of the local file-system, but memory  and other storage or output  mediums can  be employed by some objects.  You could for instance, write data to a printer, a command line, or an audio output device.

Making a `Write` call will result in the object reading the  total amount of bytes from the provided `Buffer`, as indicated by the `Length` parameter. If positioning is supported by the object, it will start the write operation from the  point determined by its Position field. The `Position` field will be incremented to `Position + Length` if the `Write` call succeeds.  Further calls to Write will typically begin from the  position set by previous Write calls.  If you need to alter the current data position of an object, make a call to the [`Seek`](#Seek) action.

If the object is at capacity (i.e. it cannot store or output any more data) then it may attempt to increase its data space to write out the entire buffer that you have provided.  If it cannot do this, it will try to write out as much information as it can and return an `ERR_Okay` error code.  If it cannot write out any data, it will return a fail code.

To check how much data was written during  a Write call, check the Result parameter to see if it matches the Length value that you originally supplied.

### Implementation

The `Write` action was initially provided in order to support the writing of data to Files.  Despite this intention, any class that supports a data storage area should support the Write action for managing raw data.

The `Buffer` parameter points directly to the area that contains the data that should be written to your object.  The Length parameter indicates the byte size of the Buffer.  If the Length exceeds the total amount of space available for writing data, return an error code of `ERR_LowCapacity`.

Your class should support a `Position` field in its structure to indicate the byte position from which the `Write` action will start writing data. After the write operation, you must increment the `Position` field by the amount of bytes that were written to the object's data store.  This will provide the developer more versatility when it comes to reading and writing data.  You should also consider supporting the Seek action to manipulate the `Position` field.

Before returning, your support routine must set the Result parameter to indicate the total amount of bytes that were written to the object.
