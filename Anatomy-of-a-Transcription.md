Hands down, the most complicated part of this app is keeping track of how transcriptions change throughout the app and specifically in the `TranscriptionStore`. Before going over all of the actions in the `TranscriptionsStore`, I think it's important to understand the structure of a `Transcription` and how it changes by using the Editor.

### The Anatomy of a Transcription
I'd like to provide an overview of the `Transcription` model, as it appears in the app, and explain all attributes on that model. You can find the model defined [here](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L25) in the code.

`id: types.identifier`  
This is the unique identifier that is used on each transcription to help identify it in the `TranscriptionStore.all` [map object](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L46). The ID here is the same one assigned to a transcription in [TOVE](https://github.com/zooniverse/tove).

`flagged: types.optional(types.boolean, false)`  
This is the top-level attribute to determine if a transcription contains any flagged lines. This `boolean` also determines if a transcription shows the red "flag" marker when viewing an index of several transcriptions.

`frame_order: types.array(types.string)`  
This array keeps track of the correct order of each frame when rearranging them using the FilmstripViewer. The FilmstripViewer allows a user to drag pages left and right, thus changing the order of the pages. This array is necessary because a JS Map object is not allowed to change the order of keys within the object, thus this object is required to determine the order of each page in the FilmstripViewer.

A transcription does not come fresh from TOVE with a `frame_order` populated with keys. The value is set with the appropriate keys whenever pages are [rearranged](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L359). This value is also cleared whenever a aggregation settings are [changed](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L195) for a transcription.

More info below in the "Dividing a Transcription into pages and slopes" section.

`group_id: types.optional(types.string, '')`  
This is the group identifier that can be used by research teams to collect transcriptions together. More info available on the corresponding [wiki page](https://github.com/zooniverse/text-editor/wiki/Why-%22groups%22-and-not-%22subject-sets%22%3F).

`internal_id: types.optional(types.string, '')`  
This is a unique identifier used by research teams and assigned to each subject. This can be determined by a research team and placed into the metadata before uploading subjects to Panoptes. The `internal_id` makes it easier for research teams to search for subjects in ALICE using a unique identifier known by the team.

`last_modified: types.optional(types.string, '')`  
This is an important key that makes transcription locking possible in ALICE/TOVE. TOVE uses pessimistic locking to ensure only one user can access and edit a transcription at a time. In order to do this correctly, ALICE must keep track of the timestamp each time a transcription `PATCH` occurs and pass that value via the `If-Unmodified-Since` [headers](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L313).

`low_consensus_lines: types.optional(types.integer, 0)`  
This is the number of `low_consensus_lines` returned directly from TOVE and originating from the Caesar reduction. This value is subject to change by editing the aggregation settings.

`locked_by: types.maybeNull(types.string)`  
This value provides the user name for the person who currently has a lock on the transcription. For example, if "PersonA" was viewing a transcription and had a lock on it, That transcription's `locked_by` value would read "PersonA." If "PersonB" then tries to access that subject, they'll see a modal saying the transcription is locked by `PersonA`.

`pages: types.optional(types.integer, 0)`  
This is the number of pages on each subject _without_ taking slope values into effect. Ex: if a transcription.text object consisted of `frame0`, `frame1`, and `frame2`, there would be three pages.

`parameters: types.optional(types.frozen())`  
This is a frozen object of all aggregation parameters used to reaggregate a subject. Whenever a user reaggregates a subject using the "edit aggregation settings" modal, the values of that modal will be entered into this object. This is used by researchers to determine how particular transcriptions might have been adjusted.

`reducer: types.maybeNull(types.string)`  
Similar to the above, this is the name of the reducer used when reaggregating a transcription: either the "DBScan" or "Optics" reducer.

`status: types.optional(types.string, '')`  
This is the string status value of a transcription that will help determine how close it is to being the accepted final transcription. Users may change this value based on their permissions for any project (admin, editor, viewer). You can see how this value changes in the `updateApproval` [function](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L508).

`text: Extension`  
This is easily the most important key here and contains all of the transcription data. This is defined here as an `Extension` to only allow keys [starting with the word "frame"](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L19). Within each of these `frame_` keys are arrays of `Reduction` [instances](https://github.com/zooniverse/text-editor/blob/master/src/store/Reduction.js). This is the reason there are so many references to `self.current.text.get(key)` in the code.

`transcribed_lines: types.optional(types.number, 0)`  
A count of all the transcribed lines in a transcription. It's important to note here that a user clicking the "Add Line" button on the UI _does not_ affect this number. See the `addLine` [function](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L80).

`updated_at: types.optional(types.string, '')`  
A timestamp value denoting the last time this transcription was updated. This value is set on the backend.

`updated_by: types.optional(types.string, '')`  
A string denoting which user most recently edited this transcription. This value is set on the backend.

### Dividing a Transcription into pages and slopes
When a transcription first comes from Caesar into TOVE, then ALICE, it may contain several keys on the text object (eg: `frame0`, `frame1`, `frame2`, etc.). However, the [FilmstripViewer](https://projects.invisionapp.com/d/main#/console/17925240/371813754/preview) requires that frames can be divided into their respective slopes. 

For example, `transcriptionStore.current.text.frame0` is an array of transcription lines. Some of those transcription lines may have `slope_label: 0`, others may have `slope_label: 1`, etc. Those would constitute two separate parts of the page. For example `slope_label: 0` may be a slope of zero degrees, and `slope_label: 1` may be a slope of 90 degrees. 

There's a [function](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L254) on the store to help divide these keys (`frame0`, `frame1`...) into their rightful slope divisions. It's important to consider how a transcription can be divided when rearranging keys. Consider the following example:

![Simple Filmstrip Viewer](https://user-images.githubusercontent.com/14099077/92280891-1152ec00-eec0-11ea-8a34-7e0b5cc165fc.png)  
This transcription has two frames (`frame0` and `frame1`). Noticing the black border around the first two thumbnails, you can tell `frame0` contains transcribed lines with two different `slope_labels`. Those slope labels correspond to a slope of zero and 180 degrees. `frame1` has one `slope_label` which corresponds to 10 degrees.

The `frame_order` here is `['frame0', 'frame1']`

Now, let's see what happens when we rearrange these pages:
![Filmstrip Viewer rearrange](https://user-images.githubusercontent.com/14099077/92280932-26c81600-eec0-11ea-82cf-45dd1ef7ab3e.gif)  
Here, the pages were rearranged. However, the black border around the first two pages disappeared because `frame0` was split into two distinct frames. 

The `frame_order` is now `['frame0', 'frame1', 'frame0.1']`. Why?

The `frame_order` array is used to determine the order of pages and slopes. If `frame0` contained two separate slope values that are now divided by `frame1`, we have no choice but to separate them with a separate `frame0.1` key. In this case, `frame0.1` means we are looking at the first page of the subject (0) and viewing transcriptions with a slope_label of 1. See the `slopeHelpers` [functions](https://github.com/zooniverse/text-editor/blob/master/src/helpers/slopeHelpers.js).

This above is why some parts of the code refer to a key on the `self.current.text` object as `frame0` or `frame0.1`. This is illustrated in the `currentKey` [view](https://github.com/zooniverse/text-editor/blob/master/src/store/TranscriptionsStore.js#L591) when we try to get the current text key using the full declaration `frame0.1` using the subject page number (0) and slope value (1). If that value exists on the `text` object, we know that is the active key. Otherwise, we should look at the `frame0` transcriptions.

