Welcome to the Image-Uploader-Challenge wiki!

Drag and Drog API
- [Using the HTML5 Drag and Drop API](https://web.dev/drag-and-drop/)
- [js-drag-and-drop-vanilla-js](https://www.digitalocean.com/community/tutorials/js-drag-and-drop-vanilla-js-es)
- [How to use the Drag and Drop API](https://flaviocopes.com/drag-and-drop/)
- [Read files in JavaScript](https://web.dev/read-files/#select-input)

_The target is the drop zone (or set of drop zones) that accepts the data the user is trying to drop. Keep in mind that not all elements can be targets._
_To help the user understand how to interact with your interface, use the dragenter, dragover and dragleave event handlers. _
_we can’t just drag any element, we can’t also just drop into any element. _
_To make an element a drop target you listen for its dragover event and you either return false from it, or you call preventDefault() on the event passed_
__The events we can interact with on the draggable element are:__

    __dragstart__
    __drag__
    __dragend__

__On the drop target:__

    __dragenter__
    __dragover__
    __dragleave__
    __drop__
_If the user releases the mouse, the dragend event is fired on the element that is being dragged, and a drop event is fired on the drop target._