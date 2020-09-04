The `UndoManager` is a piece of MobX State Tree [middleware](https://www.npmjs.com/package/mst-middlewares/v/3.12.1#undomanager) that is used primarily in the app to control the "undo" functionality of going back to a previous state. 

#### What is it bound to?
`UndoManager` first appear in the `AppStore` where it is [attached](https://github.com/zooniverse/text-editor/blob/master/src/store/AppStore.js#L31) solely to the `TranscriptionsStore`. Because of this, the `undoManager` does not track **any** state changes besides those in the transcriptions store.

#### How does it work?
For the most part, all transcription state history is recorded for the `undoManager` which will then know what the state should revert to when the "undo" button is pressed and the `undo` [function](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L487) occurs. 

#### Should we ever ignore history?
Sometimes we want to ignore state changes and hide the `undoManager` from going too far back in time. The is why `undoManager.withoutUndo()` appears in some places throughout the transcriptions store. A perfect example of this is considering what happens when the Editor page first loads. When the first load happens, we want all of our changes to occur, setting the current transcription, assigning slope values, loading up extracts etc. However, we want the history to be tracked after this first load occurs, so all of those events previously listed will be ignore with the `.withoutUndo` wrapper.

The `getSlopeKeys` [function](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L254) is a great example of this. On first load of the Editor page, we run this function without committing any of the changes to history. However, sometimes we may later manipulate the transcription, alter these slope keys, and want those changes to be tracked by the `undoManager`. Because of that, later calls (after the initial load) to `getSlopeKeys` are committed to history so we can then go back in time when clicking the "undo" button.

#### What should I remember to do?
Whenever making changes to the `TranscriptionsStore`, it is **very** important to think of how changes will interact with the `undoManager`. Keep in mind, even some changes like opening a transcription modal are tracked by the store, so it's important to be intentional here. 

Also, ALICE [auto-saves a transcription](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L497) whenever the undo button is pressed, so it's important to keep in mind how the state is changing over time and being saved back to TOVE.