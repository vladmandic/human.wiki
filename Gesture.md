# Gesture Recognition

Gesture recognition is done by looking up coordinates of different detected landmarks  

Entire implementation is in `src/gesture.js` and can be further extended with additional rules  

There are three pre-defined methods:

- face(): implements:
  - "*facing `<left|camera|right>`*"
  - "*blink `<left|right>` eye*"
  - "*mouth `<percentage>` open*"  
  - "*head `<up|down>`*"  
- iris(): implements:
  - "*iris looking at camera*"
- body(): implements:
  - "*leaning `<left|right>`*"
  - "*raise `<left|right>` hand*"
  - "*i give up*"
- hand(): implements:
  - "*`<finger>` forward `<finger>` up*"

Example output of `result.gesture`:

```js
[
  {face: "0", gesture: "facing camera"}
  {face: "0", gesture: "head up"}
  {iris: "0", gesture: "looking at camera"}
  {body: "0", gesture: "i give up"}
  {body: "0", gesture: "leaning left"}
  {hand: "0", gesture: "thumb forward middlefinger up"}
]
```

Where number after gesture refers to number of person that detection belongs to in scenes with multiple people.
