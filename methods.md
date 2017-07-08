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

{% lang="swift" %}
```swift
.background(color: UIColor)
```

### Corder Radius

#### Struct

{% lang="swift" %}
```swift
.corner(radius: UIColor)
```

### Fade

#### Struct

##### Fade In

View fades to 100% opacity.

{% lang="swift" %}
```swift
.fadeIn
```

##### Fade Out

View fades to 0% opacity.

{% lang="swift" %}
```swift
.fadeOut
```

##### Dynamic Fade

View fades to the given opacity.

{% lang="swift" %}
```swift
.fade(_ opacity: Double)
```

### Rotate

#### Struct

{% lang="swift" %}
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

{% lang="swift" %}
```swift
.size(_ size: CGSize)
```

### Spring

#### Struct

{% lang="swift" %}
```swift
.spring(stiffness: CGFloat, damping: CGFloat)
```

### Border Color

#### Struct

{% lang="swift" %}
```swift
.border(color: UIColor)
```

### Border Width

#### Struct

{% lang="swift" %}
```swift
.border(width: CGFloat)
```

### Shadow Path

#### Struct

{% lang="swift" %}
```swift
.shadow(path: CGPath)
```

### Shadow Color

#### Struct

{% lang="swift" %}
```swift
.shadow(color: UIColor)
```

### Shadow Offset

#### Struct

{% lang="swift" %}
```swift
.shadow(offset: CGSize)
```

### Shadow Opacity

#### Struct

{% lang="swift" %}
```swift
.shadow(opacity: Float)
```

### Shadow Radius

#### Struct

{% lang="swift" %}
```swift
.shadow(radius: CGFloat)
```

### Depth

#### Struct

{% lang="swift" %}
```swift
.depth(offset: CGSize, opacity: Float, radius: CGFloat)
```

{% lang="swift" %}
```swift
.depth(_ depth: (CGSize, Float, CGFloat))

### Position

#### Struct

{% lang="swift" %}
```swift
.position(_ point: CGPoint)
```

### Scale

#### Struct

{% lang="swift" %}
```swift
.scale(x: CGFloat, y: CGFloat, z: CGFloat)
```

{% lang="swift" %}
```swift
.scale(_ xy: CGFloat)
```

### Spin

#### Struct

{% lang="swift" %}
```swift
.spin(x: CGFloat, y: CGFloat, z: CGFloat)
```

{% lang="swift" %}
```swift
.spin(_ point: CGPoint, z: CGFloat)
```

{% lang="swift" %}
```swift
.spin(_ z: CGFloat)
```

### Translate

#### Struct

{% lang="swift" %}
```swift
.translate(x: CGFloat, y: CGFloat, z: CGFloat)
```

{% lang="swift" %}
```swift
.translate(_ point: CGPoint, z: CGFloat)
```

### zPosition

#### Struct

{% lang="swift" %}
```swift
.zPosition(_ position: CGFloat)
```

### Delay

#### Struct

{% lang="swift" %}
```swift
.delay(_ time: TimeInterval)
```

### Duration

#### Struct

{% lang="swift" %}
```swift
.duration(_ time: TimeInterval)
```

### Timing Function

#### Struct

{% lang="swift" %}
```swift
.timingFunction(_ timingFunction: CAMediaTimingFunction)
```

{% lang="swift" %}
```swift
.timingFunction(type: CAMediaTimingFunctionType)
```

### Completion

#### Struct

{% lang="swift" %}
```swift
.completion(_ execute: @escaping () -> Void)
```

































{% endmethod %}