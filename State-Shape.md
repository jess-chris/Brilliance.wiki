```
This file maps our state shape and paths we'll need in reducer
Start at top level of state:


state: {
    sessions: {},
    tracks: {}
}

--> state.tracks
tracks: {
    id: {},
    all_tracks: []
}

--> state.tracks[id]
tracks[id] = {
    id: Number,
    content: String,
    comments: {},
    annotations: {},
}

--> state.tracks[id].comments
comments = {
    id: {},
    track_comments: [comment, comment, ...]
}

--> state.tracks[id].comments[id]
comments[id] = {
    id: Number,
    track_id: Number,
    content: String, 
    votes: Number
}

--> state.tracks[id].annotations
annotations = {
    id: {},
    all_annotations: [annotation, annotation, ...]
}

--> state.tracks[id].annotations[id]
annotations[id] = {
    id: Number,
    track_id: Number,
    content: String, 
    votes: number,
    annotation_comments: {}
}

--> state.tracks[id].annotations[id].comments
comments = {
    id: {},
    annotation_comments: [comment, comment, ...]
}

--> state.tracks[id].annotations[id].comments
comments[id] = {
    id: Number,
    annotation_id: Number,
    content: String, 
    votes: Number
}
```