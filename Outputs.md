# Outputs

Result of `humand.detect()` method is a single object that includes data for all enabled modules and all detected objects  
`Result` object also includes `persons` getter which when invokes sorts results according to person that particular body part belongs to  
`Result` object can also be generated as smoothened time-based interpolation from last known `Result` using `human.next()` method


- [**Result Interface Specification**](https://vladmandic.github.io/human/typedoc/interfaces/Result.html)  
- [**Sample Result JSON**](../assets/sample-result.json)
- [**Sample Persons JSON**](../assets/sample-persons.json)

<br>

Simplified documentation of `Result` object type:

```js
result: Result = {
  timestamp:       // timestamp in miliseconds when detection occured
  canvas:          // optional processed canvas
  face:            // <array of detected objects>
  [
    {
      id,          // <number> face id number
      score,       // <number> overall detection score returns faceScore if exists, otherwise boxScore
      faceScore    // <number> confidence score in detection box after running mesh
      boxScore     // <number> confidence score in detection box before running mesh
      box,         // <array [x, y, width, height]>, clamped and normalized to input image size
      boxRaw,      // <array [x, y, width, height]>, unclamped and normalized to range of 0..1
      mesh,        // <array of 3D points [x, y, z]> 468 base points & 10 iris points, normalized to input impact size
      meshRaw,     // <array of 3D points [x, y, z]> 468 base points & 10 iris points, normalized to range of 0..1
      annotations, // <list of object { landmark: array of points }> 32 base annotated landmarks & 2 iris annotations
      age,         // <number> estimated age
      gender,      // <string> 'male', 'female'
      genderScore  // <number> confidence score in gender detection
      embedding,   // <array>[float] vector of number values used for face similarity compare
      iris,        // <number> relative distance of iris to camera, multiple by focal lenght to get actual distance
      emotion:     // <array of emotions> returns multiple possible emotions for a given face, each with probability
      [
        {
          score,       // <number> probabily of emotion
          emotion,     // <string> 'angry', 'disgust', 'fear', 'happy', 'sad', 'surprise', 'neutral'
        }
      ],
      rotation: {
        angle:     // 3d face rotation values in radians in range of -pi/2 to pi/2 which is -90 to +90 degrees                 
          {
            roll,  // roll is face lean left/right, value of 0 means center
            yaw,   // yaw is face turn left/right, value of 0 means center
            pitch, // pitch is face move up/down, value of 0 means center
          }
        matrix: [] // flat array of [3,3] that can be directly used for GL matrix rotations such as in Three.js
        gaze:
        {
          bearing,  // direction of gaze in radians 
          strength, // strength of a gaze at a direction of angle
        },
      }
      tensor:      // if config.face.detector.return is set to true, detector will return
                   // a raw tensor containing cropped image of a face
                   // note that tensors must be explicitly disposed to free memory by calling tf.dispose(tensor);
    }
  ],
  body:            // <array of detected objects>
  [
    {
      id,          // body id number
      score,       // <number>, overal detection score, only used for 'posenet', not used for 'blazepose'
      keypoints,   // for 'posenet': <array of 2D landmarks [ score, landmark, position [x, y] ]> 17 annotated landmarks
                   // for 'blazepose': <array of 2D landmarks [ score, landmark, position [x, y, z], presence ]>
                   //   39 annotated landmarks for full or 31 annotated landmarks for upper
                   //   presence denotes probability value in range 0..1 that the point is located within the frame
      box,         // <array [x, y, width, height]>, clamped and normalized to input image size
      boxRaw,      // <array [x, y, width, height]>, unclamped and normalized to range of 0..1     
    }
  ],
  hand:            // <array of detected objects>
  [
    {
      id,          // hand id number
      score,       // <number>, overal detection confidence score
      box,         // <array [x, y, width, height]>, clamped and normalized to input image size
      boxRaw,      // <array [x, y, width, height]>, unclamped and normalized to range of 0..1
      keypoints,   // <array of 3D points [x, y, z]> 21 points
      annotations, // <object containing annotated 3D landmarks for each finger> 6 fingers
      landmarks,   // <object containing logical curl and direction values for each finger> 5 fingers
    }
  ],
  object:          // <array of detected objects>
  [
    {
      score,       // <number>
      class,       // <number> class id based on coco labels
      label,       // <string> class label based on coco labels
      box,         // <array [x, y, width, height]>, clamped and normalized to input image size
      boxRaw,      // <array [x, y, width, height]>, unclamped and normalized to range of 0..1
    }
  ],
  gesture:         // <array of objects object>
  [
    gesture-type: { // type of a gesture, can be face, iris, body, hand
      id,          // <number>
      gesture,     // <string>
    }
  ],
  performance: {  // performance data of last execution for each module measuredin miliseconds
                   // note that per-model performance data is not available in async execution mode
    frames,        // total number of frames processed
    cached,        // total number of frames where some cached values were used
    backend,       // time to initialize tf backend, keeps longest value measured
    load,          // time to load models, keeps longest value measured
    image,         // time for image processing
    gesture,       // gesture analysis time
    body,          // model time
    hand,          // model time
    face,          // model time
    agegender,     // model time
    emotion,       // model time
    change,        // frame change detection time
    total,         // end to end time
  },
  persons:         // virtual object that is calculated on-demand by reading it
                   // it unifies face, body, hands and gestures belonging to a same person under single object
  [
    id,            // <number>
    face,          // face object
    body,          // body object if found
    hands: {
      left,        // left hand object if found
      right,       // right hand object if found
    }
    gestures: []   // array of gestures
  ]
}
```
