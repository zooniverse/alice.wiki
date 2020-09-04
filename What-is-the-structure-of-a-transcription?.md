Hands down, the most complicated part of this app is keeping track of how transcriptions change throughout the app and specifically in the `TranscriptionStore`. Before going over all of the actions in the `TranscriptionsStore`, I think it's important to understand the structure of a `Transcription` and how it changes by using the Editor.

#### The Anatomy of a Transcription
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
`locked_by: types.maybeNull(types.string)`
`pages: types.optional(types.integer, 0)`
`parameters: types.optional(types.frozen())`
`reducer: types.maybeNull(types.string)`
`status: types.optional(types.string, '')`
`text: Extension`
`transcribed_lines: types.optional(types.number, 0)`
`updated_at: types.optional(types.string, '')`
`updated_by: types.optional(types.string, '')`

#### Dividing a Transcription into pages and slopes
When a transcription first comes from Caesar into TOVE, it may contain several keys on the text object (eg: `frame0`, `frame1`, `frame2`, etc.). However, the [FilmstripViewer](https://projects.invisionapp.com/d/main#/console/17925240/371813754/preview) requires that frames can be divided into their respective slopes. 

For example, `transcriptionStore.current.text.frame0` is an array of transcription lines. Some of those transcription lines may have `slope_label: 0`, others may have `slope_label: 1`, etc. Those would constitute two separate parts of the page. For example `slope_label: 0` may be a slope of zero degrees, and `slope_label: 1` may be a slope of 90 degrees. 

In order to divide these keys (`frame0`, `frame1`...) into their rightful slope divisions, 