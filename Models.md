# Models

## Default models in Human library

Default models in Human library are:

- **Face Detection**: MediaPipe BlazeFace-Back
- **Face Mesh**: MediaPipe FaceMesh
- **Face Iris Analysis**: MediaPipe Iris
- **Emotion Detection**: Oarriaga Emotion
- **Gender Detection**: Oarriaga Gender
- **Age Detection**: SSR-Net Age IMDB
- **Body Analysis**: PoseNet
- **Face Embedding**: Sirius-AI MobileFaceNet Embedding

## Notes

**Face detection** can be switched from `BlazeFace` to `FaceBoxes` for use in NodeJS as `BlazeFace` is currently not supported in NodeJS  

Note that `FaceMesh` requires `BlazeFace` as their execution is performed in a single pipeline  

Additionally, there are two versions of `BlazeFace`: `back` optimized for detection of smaller faces and `front` optimized for detection of large faces

<br>

**Body detection** can be switched from `PoseNet` to `BlazePose` depending on the use case:

- `PoseNet`: Works with multiple people in frame, works with only partial people  
  Best described as works-anywhere, but not with great precision
- `BlazePose`: Works with single person in frame and that person should be fully visibile  
  But if conditions are met, it returns far more details (39 vs 17 keypoints) and is far more accurate  
  Furthermore, it returns 3D approximation of each point instead of 2D
- `BlazePose-Upper`: Works with single person in frame and that person should have upper body in frame
  Good for use-case such as sitting in front of webcam. It returns 31 keypoints along with 3D approximations

<br>

**Gender detection** can be switched from the default model to `SSR-Net` trained on IMDB dataset

<br><hr><br>

## List of all models included in Human library

<br>

| Model Name | Model Definition Size | Model Definition | Weights Size | Weights Name | Num Tensors |
| ---------- | --------------------- | ---------------- | ------------ | ------------ | ----------- |
| MediaPipe MediaPipe BlazeFace (Front) |  51K | blazeface-front.json | 393K | blazeface-front.bin | 73 |
| MediaPipe BlazeFace (Back) |  78K | blazeface-back.json | 527K | blazeface-back.bin | 112 |
| MediaPipe FaceMesh |  88K | facemesh.json | 2.9M | facemesh.bin | 118 |
| MediaPipe Iris | 120K | iris.json | 2.5M | iris.bin | 191 |
| Oarriaga Emotion |  18K | emotion.json | 802K | emotion.bin | 23 |
| SSR-Net Age (IMDB) |  93K | age-ssrnet-imdb.json | 158K | age-ssrnet-imdb.bin | 158 |
| SSR-Net Gender (IMDB) |  92K | gender-ssrnet-imdb.json | 158K | gender-ssrnet-imdb.bin | 157 |
| Oarriaga Gender |  30K | gender.json | 198K | gender.bin | 39 |
| PoseNet |  47K | posenet.json | 4.8M | posenet.bin | 62 |
| MediaPipe BlazePose | 158K | blazepose.json | 6.6M | blazepose.bin | 225 |
| MediaPipe HandPose (HandDetect) | 126K | handdetect.json | 6.8M | handdetect.bin | 152 |
| MediaPipe HandPose (HandSkeleton) | 127K | handskeleton.json | 5.3M | handskeleton.bin | 145 |
| Sirius-AI MobileFaceNet | 125K | mobilefacenet.json | 5.0M | mobilefacenet.bin | 139 |
| FaceBoxes | 212K | faceboxes.json | 2.0M | faceboxes.bin | N/A |

<br>

*Note: All model definitions JSON files are parsed for human readability*
