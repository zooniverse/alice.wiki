While some of the code is ALICE is rather straightforward, the TranscriptionsStore is a bit bloated. If I were given time to reorganize the code, this is the first part of the repo where I would start. The code here could easily be separated into different files or abstracted into multiple stores. I'd like to spend some time explaining the code here to hopefully avoid any confusion. 

### The TranscriptionsStore object  

`activeTranscriptionIndex: types.maybe(types.integer)`  
This is the index of the transcribed line that is currently [open](https://projects.invisionapp.com/d/main#/console/17925240/371813757/preview). For example, If we are looking at the second transcription in the `self.current.text.frame0` array, that Reduction will appear in the modal. 

`all: types.map(Transcription)`  
All transcriptions that have been fetched from TOVE. These are usually the transcriptions that appear on the transcriptions index page.

`asyncState: types.optional(types.string, ASYNC_STATES.IDLE)`  
What is the state of fetching or patching a transcription? This should usually be wrapped with `withoutUndo` since we don't want to revert the state when pressing the "undo" button. States here include: IDLE, READY, LOADING, and ERROR.

`current: types.safeReference(Transcription)`  
What is the current transcription viewed on the editor screen? The current transcription should contain the full `text` object which may be missing from other transcriptions in the `all` map object.

`error: types.maybeNull(TranscriptionError)`  
What is the error returned from TOVE when trying to PATCH or retrieve a transcription?

`index: types.optional(types.number, 0)`  
What is the current page index of the subject we're looking at? The index here should match a subject's (from Panoptes) `locations` key. Consider that most subjects are multi-image subjects. A subject may have `locations: ['location.com/first.png', 'location.com/second.png']`. Those locations would align with the `frame0` and `frame1` keys in the transcription `text` object. Ex: if we select the second page of a subject via the filmstrip viewer, we would be looking at `frame1` text and the image would be "location.com/second.png" per the example above.

`extractUsers: types.optional(types.frozen())`  
This object contains userIds and display_names for extracts attached to the `current` transcription. This is mainly used to make extract/reduction mapping easier. An example of this may be:
```
{
   123: "zooTester1",
   456: "zooTester2",
   ...
}
```

`page: types.optional(types.number, 0)`  
**This can be confusing/not to be confused with the page of a current transcription.** This maps to the current page of transcriptions we're retrieving from TOVE. Ex: when navigating to the transcriptions index page, by default we ask TOVE for the first page of 30 transcriptions. We can go to the next page and ask TOVE for the next 30 transcriptions. 

`patchQueue: types.array(types.frozen())`  
This queue was introduced to solve the issue of many PATCH requests hitting TOVE in quick succession and leading to `409` errors. This can easily happen by pressing the "undo" button very quickly since a save to TOVE happens with each undo. Instead, whenever a PATCH occurs, all PATCH requests are saved in this queue for [three seconds](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L23). Once three seconds elapse, the most recent save is taken from this queue and sent to TOVE. Other items in the queue are pruned. More info [here](https://github.com/zooniverse/text-editor/pull/188).

`showSaveTranscriptionError: types.optional(types.boolean, false)`  
If there was an error when GETing or PATCHing to TOVE, an error should appear on the top of the editor page. However, a user can dismiss that error by selecting the close button.

`slopeIndex: types.optional(types.number, 0)`  
Which slopes are we currently looking at on the editor? Keep in mind, a `text` object consists of different frames - eg. `frame0`, `frame1`, and each frame consists of an array of transcribed lines. Those transcribed lines may have different slopes, and our editor is only concerned with showing one active slope value at a time.

See `slope_label` [here](https://github.com/zooniverse/text-editor/wiki/Anatomy-of-a-Reduction) and "Dividing a Transcription into pages and slopes" [here](https://github.com/zooniverse/text-editor/wiki/Anatomy-of-a-Transcription).

`slopeDefinitions: types.optional(types.frozen(), {})`  
What is the actual slope degree that we're looking at? Ex:
```
{
    frame0.0: 0,
    frame0.1: 180,
    frame1.0: 6
}
```

`slopeKeys: types.array(types.string)`  
What are the entire slope keys that may be available for a given transcription. These are the complete, written out values containing a page index and slope label. Ex: `["frame0.0", "frame0.1", frame1.0]`. In this example array, the editor could select three different values of transcriptions (zero-indexed): the first subject image with the first slope labels, the first subject image with the second slope labels, or the second subject image with the first slope labels.

`totalPages: types.optional(types.number, 1)`  
How many pages are available in this subject. This maps more closely to the number of images in the multi-image subject. Ex: `["frame0.0", "frame0.1", frame1.0]` would have two total pages with `frame1` mapping to the final page.

`rawExtracts: types.array(types.frozen())`  
What are the extracts directly returned from Caesar? These are used to help map the relationship between extracts and reductions. Each extract in this array has the following structure.
```
{
    data: {
      aggregation_version: Number,
      frame#: {
        gold_standard: bool,
        points: {
          x: Array of arrays of X values,
          y: Array of arrays of Y values
        },
        slope: Array of slope degrees,
        text: Array of array of strings
      },
      time: time in ticks, ex: "1520450162.125",
      user_id: unique Panoptes user id
    }
}
```

`parsedExtracts: types.array(types.frozen())`  
A cleaned up version of the `rawExtracts` after reconciling them with the reduction. This array becomes a more human-readable array of individual transcriptions. Ex: 
```
[
  [{
    goldStandard: bool,
    slope: Number,
    text: String,
    time: Timestamp (ex: "2018-01-25T17:39:47.000Z"),
    x1: Number,
    x2: Number,
    y1: Number,
    y2: Number
  }]
]
```

### The TranscriptionsStore actions  
As of September 8, 2020, these are the actions associated with the TranscriptionsStore.

___

`function arrangeExtractsByUser()`  
This function takes all of the raw extracts available and reorganizes them into an object with user ids as keys and each key containing an array of all extracts for that user. This is probably overkill, as each user _should_ only transcribe a subject once, but this would cover the use case (found often in staging) of one user transcribing a subject multiple times.

___

`function afterAttach()`  
This function attached a `reaction` event the the store. Whenever the `asyncState` is set to an error, set `showSaveTranscriptionError: true`. Otherwise, if all is ok and `asyncState` is ready, we can hide the transcription error since our PATCH was successful.

___

`function addLine(index)`  
Create a new `Reduction` line and attach it to the current page and slope label. We need to reset parsed extracts after all is done (self.setParsedExtracts) to account for the new line.

___

`function changeIndex(index, slopeIndex)`  
This happens when changing to a different page using the `FilmstripViewer`. Change to the new page image and the new `slopeIndex` we are looking at.

___

`function checkForFlagUpdate()`  
This function is necessary when flagging or unflagging an individual transcription line. We need to check if the entire transcription object should also be marked `flagged`.

___

`const checkIfLocked = flow(function * checkIfLocked()`  
Get the current transcription again from TOVE and check if it is locked by another user. This might seem a bit odd at first, but it serves one use case. Let's say a user leaves their computer for three hours when viewing transcription "123." Once the user returns after three hours, the frontend will need to ping TOVE again to see if a different user is currently viewing transcription "123." If so, the user who left for three hours will be locked out of viewing the transcription since their lock expired during the three hours they were away.

___

`function createTranscription(transcription, last_modified = '')`  
After selecting which transcription to view from TOVE, take that transcription response from TOVE, and transform/parse it into the Transcription model defined in ALICE.

___

`function deleteCurrentLine()`  
Remove the current active transcription line (open in the modal) from the transcription.

___

`const reaggregateDBScan = flow(function * reaggregateDBScan(params)`  
Redefine the current transcription based on the params defined in the DB Scan modal. These parameters will also be saved to TOVE.

___

`const reaggregateOptics = flow(function * reaggregateOptics(params)`  
Redefine the current transcription based on the params defined in the Optics modal. These parameters will also be saved to TOVE.

___

`function redefineTranscription(reduction)`  
After editing transcription settings using (`reaggregateDBScan` or `reaggregateOptics`), take the result from Caesar and create a new transcription in ALICE. Several items need to be redefined here, including reseting the `text` object completely and resetting the slope keys.

___

`const fetchExtracts = flow(function * fetchExtracts(id)`  
Get extracts for the current transcription from Caesar ,including the transcription reduction (data), user info (userId), and classification time (classificationAt). After getting these extracts, begin the magic of reconciling them with the current transcription (`self.arrangeExtractsByUser`, `self.getTranscriberInfo`, `self.setParsedExtracts`).

___

`const fetchTranscriptions = function * fetchTranscriptions(page = 0, shouldReset = true)`  
Get transcriptions from TOVE for a particular page. 

___

`function getLastModified(response)`  
Simple function to get the `last-modified` header from a response. This helps when PATCHing so TOVE knows the most recent time a transcription was modified (required for locking).

___

`function getSlopeKeys(commitToHistory = true)`  
As explained [here](https://github.com/zooniverse/text-editor/wiki/Anatomy-of-a-Transcription#dividing-a-transcription-into-pages-and-slopes) and as explained in the `transcriptionsStore.slopeKeys`, transcriptions can be viewed by their subject index and also the active slope index. This function goes through each frame in the `text` object and determines what slope labels would be available for each page. For example, the following `text` object:

```
  frame0: [{..., slope_label: 0}, {..., slope_label: 1}],
  frame1: [{..., slope_label: 0}, {..., slope_label: 1}]
```

would return `['frame0.0', 'frame0.1', 'frame1.0', 'frame1.1']`. The function also needs to account for a situation where frames are split into separate keys, as illustrated in the [wiki](https://github.com/zooniverse/text-editor/wiki/Anatomy-of-a-Transcription#dividing-a-transcription-into-pages-and-slopes).

___

`const getTranscriberInfo = flow(function * getTranscriberInfo(arrangedExtractsByUser)`  
Take all user ids for individuals who transcribed this subject and get that user info from Panoptes. This is used mainly to get the user `display_name`.

___

`function saveMostRecentPatch()`  
As noted elsewhere, patch requests are collected in three-second intervals to avoid the issue of having too many PATCH requests bombard TOVE in quick succession. After three seconds have elapsed, this function sends the most recent PATCH to TOVE.
___

`function enqueuePatch(query)`  
This starts the process of queueing PATCH requests in three-second intervals, using a timeout, and saving the most recent patch with `saveMostRecentPatch` after three seconds have passed.
___

`const patchTranscription = flow(function * patchTranscription(query)`  
Save a transcription using the query provided as an argument. An `If-Unmodified-Since` header must be provided or TOVE will reject the PATCH.
___

`function rearrangePages(keys)`  
Rearrange pages based on the new keys provided. This function is a bit more complex because some keys must be merged depending on how keys are rearranged. For example, lets say a `transcription.text` object has this state:
```
{
  frame0: [],
  frame1: [],
  frame0.1: []
}
```

but it in being rearranged to the following state: `['frame0', 'frame0.1', 'frame1']`. In this case, `frame0` and `frame0.1` would be merged back together since they appear alongside one another. The new `transcription.text` state would be:
```
{
  frame0: [],
  frame1: []
}
```

___

`function reset()`  
This resets several items on the `TranscriptionsStore`
___

`const retrieveTranscriptions = flow(function * retrieveTranscriptions(query)`  
Get transcriptions depending on the query provided as an argument. This query might also include filtering and sorting params. Create a new ALICE transcription object from each transcription retrieved from TOVE.
___

`function saveTranscription()`  
Not to be confused with `patchTranscription`, this PR prepares the transcription for how it will be saved by TOVE and passes it into `enqueuePatch` as an argument. It basically takes the ALICE transcription object and translates it back into the form TOVE wants to see. It's important to remember that all patches contain the same information. While it may seem strange to enqueue several patches and only send the most recent one to TOVE, all requests contain the same tags and objects, so it's only imperative to save the most recent request, which will also contain all changes in previous patches.
___

`const selectTranscription = flow(function * selectTranscription(id = null)`  
Select the transcription you want to view in the editor. This will request the Transcription _again_ from TOVE, but TOVE will then return the **entire** transcription object (including the `text` object), since we are hitting the route for an individual transcription. This also handles fetching extracts and sorting out slope values.
___

`function setActiveTranscription(id)`  
This sets the index value for the transcription line currently being examined in the modal.
___

`function setParsedExtracts(arrangedExtractsByUser, commitToHistory = true)`  
This PR does the grunt work of reconciling extracts and reductions. The meat of this work is done in the `mapExtractsToReductions` function, which is explained in a separate wiki page. This is the final step in turning raw extracts into something more human-readable to ALICE to display on the frontend.

___

`function setTextObject(newState)`  
Reset the text object after rearranging transcription lines in the editor. After resetting the text object, extracts will have to be parsed again to account for the new index positions.
___

`function setTranscription(transcription)`  
Add a transcription retrieved from TOVE to the list of `all` transcriptions tracked by the `TranscriptionsStore`.
___

`function toggleError()`  
Show or hide the transcription error on the top of the editor page. This is only visible if an error returns from TOVE after an unsuccessful GET or PATCH request.
___

`function undo()`  
Step back in time to the previous `TranscriptionsStore` state. __Only__ save the transcription to TOVE if there is a difference between the previous and new transcription state. The check is necessary because the `TranscriptionStore` can change without the transcription object changing, and we don't always want to PATCH to TOVE if there isn't a difference.
___

`const unlockTranscription = flow(function * unlockTranscription()`  
Send a request to TOVE to unlock the current transcription if it is locked by the current viewer.
___

`function updateApproval(isChecked)`  
Update the status of the current transcription. The status changes based on the reviewer's access level.