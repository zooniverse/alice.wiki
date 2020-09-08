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