# Animations

Animations are not only beautiful to look at, they also tell the story of your application. Motion aims to give the building blocks necessary to create stunning animations without much effort. Motion's animation API will make maintenance a breeze and changes even easier. Simply pass in animation structs with configurable parameters. Take a look at the following available animations: 

## MotionAnimation

The basic setup of any animation is by accessing the **animate** method of a UIView or CALayer and pass in a list of MotionAnimation structs. MotionAnimation structs are configurable values that describe how to animate a property or group of properties. For example, changing the background color of a view while rotating 180 degrees would look like this in code: 

{% lang="swift" %}
```swift
let box = UIView(frame: CGRect(x: 0, y: 0, width: 100, height: 100))
box.backgroundColor = .blue
box.animate(.background(color: .red), .rotate(180), .delay(1)) 
```

In the above code example, a box view is created with a width of 100, height of 100, and an initial background color of blue. Following the general creation of the view, the *Motion animate* method is passed *MotionAnimation structs* that tell the view to animate to a red background color and rotate 180 degrees after a delay of 1 second. That's pretty much the general idea of creating animations. 

In the following section, you will learn the different animations and some very helpful tools to control time and complexity of the animation.

### Background Color

#### Struct

```swift
.background(color: UIColor)
```

### Corder Radius

#### Struct

```swift
.corner(radius: UIColor)
```

### Fade

#### Struct

##### Fade In

View fades to 100% opacity.

```swift
.fadeIn
```

##### Fade Out

View fades to 0% opacity.

```swift
.fadeOut
```

##### Dynamic Fade

View fades to the given opacity.

```swift
.fade(_ opacity: Double)
```

### Rotate

#### Struct

```swift
.rotate(x: CGFloat, y: CGFloat, z: CGFloat)
```

```swift    
.rotate(_ point: CGPoint, z: CGFloat)
```

```swift
.rotate(_ z: CGFloat)
```

### Size

#### Struct

```swift
.size(_ size: CGSize)
```

### Spring

#### Struct

```swift
.spring(stiffness: CGFloat, damping: CGFloat)
```

### Border Color

#### Struct

```swift
.border(color: UIColor)
```

### Border Width

#### Struct

```swift
.border(width: CGFloat)
```

### Shadow Path

#### Struct

```swift
.shadow(path: CGPath)
```

### Shadow Color

#### Struct

```swift
.shadow(color: UIColor)
```

### Shadow Offset

#### Struct

```swift
.shadow(offset: CGSize)
```

### Shadow Opacity

#### Struct

```swift
.shadow(opacity: Float)
```

### Shadow Radius

#### Struct

```swift
.shadow(radius: CGFloat)
```

### Depth

#### Struct

```swift
.depth(offset: CGSize, opacity: Float, radius: CGFloat)
```

```swift
.depth(_ depth: (CGSize, Float, CGFloat))

### Position

#### Struct

```swift
.position(_ point: CGPoint)
```

### Scale

#### Struct

```swift
.scale(x: CGFloat, y: CGFloat, z: CGFloat)
```

```swift
.scale(_ xy: CGFloat)
```

### Spin

#### Struct

```swift
.spin(x: CGFloat, y: CGFloat, z: CGFloat)
```

```swift
.spin(_ point: CGPoint, z: CGFloat)
```

```swift
.spin(_ z: CGFloat)
```

### Translate

#### Struct

```swift
.translate(x: CGFloat, y: CGFloat, z: CGFloat)
```

```swift
.translate(_ point: CGPoint, z: CGFloat)
```

### zPosition

#### Struct

```swift
.zPosition(_ position: CGFloat)
```

### Delay

#### Struct

```swift
.delay(_ time: TimeInterval)
```

### Duration

#### Struct

```swift
.duration(_ time: TimeInterval)
```

### Timing Function

#### Struct

```swift
.timingFunction(_ timingFunction: CAMediaTimingFunction)
```

```swift
.timingFunction(type: CAMediaTimingFunctionType)
```

### Completion

#### Struct

```swift
.completion(_ execute: @escaping () -> Void)
```

































{% endmethod %}