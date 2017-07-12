# Animations

Motion aims to give the building blocks necessary to create stunning animations without much effort. Motion's animation API will make maintenance a breeze and changes even easier. Simply pass in animation structs with configurable parameters. 

* [Code Samples](https://github.com/CosmicMind/Samples/tree/development/Projects/Programmatic/Animations)

| Background Color | Corder Radius | Fade | Rotate | Size | Spring |
| --- | --- | --- | --- | --- | --- |
| ![Background Color](http://www.cosmicmind.com/motion/animations/background_color.gif) | ![Corner Radius](http://www.cosmicmind.com/motion/animations/corner_radius.gif) | ![Fade](http://www.cosmicmind.com/motion/animations/fade.gif) | ![Rotate](http://www.cosmicmind.com/motion/animations/rotate.gif) | ![Size](http://www.cosmicmind.com/motion/animations/size.gif) | ![Spring](http://www.cosmicmind.com/motion/animations/spring.gif) |

| Border Color & Border Width | Depth | Position | Scale | Spin | Translate |
| --- | --- | --- | --- | --- | --- |
|![Border Color & Border Width](http://www.cosmicmind.com/motion/animations/border_color.gif) | ![Depth](http://www.cosmicmind.com/motion/animations/depth.gif) | ![Position](http://www.cosmicmind.com/motion/animations/position.gif) | ![Scale](http://www.cosmicmind.com/motion/animations/scale.gif) | ![Spin](http://www.cosmicmind.com/motion/animations/spin.gif) | ![Translate](http://www.cosmicmind.com/motion/animations/translate.gif) |

## MotionAnimation

The basic setup of any animation is by accessing the **animate** method of a UIView or CALayer and pass in a list of MotionAnimation structs. MotionAnimation structs are configurable values that describe how to animate a property or group of properties. For example, changing the background color of a view while rotating 180 degrees would look like this in code:

```swift
let box = UIView(frame: CGRect(x: 0, y: 0, width: 100, height: 100))
box.backgroundColor = .blue

box.animate(.background(color: .red), .rotate(180), .delay(1))
```

The above code example, a box view is created with a width of 100, height of 100, and an initial background color of blue. Following the general creation of the view, the _Motion animate_ method is passed _MotionAnimation structs_ that tell the view to animate to a red background color and rotate 180 degrees after a delay of 1 second. That's pretty much the general idea of creating animations.

In the following section, you will learn the different animations and some very helpful tools to control time and complexity of the animation.

### Background Color

Animates a view's background color to the given color. 

```swift
.background(color: UIColor)
```

### Corder Radius

Corner radius animations are generally used in transitions from one shape to another.

```swift
.corner(radius: UIColor)
```

### Fade

There are three types of fade animations:

##### Fade In

A view's opacity is animated from its current value to a value of 1, which represents full visibility.

```swift
.fadeIn
```

##### Fade Out

Animates a view's current opacity to 0, which removes the view's visibility.

```swift
.fadeOut
```

##### Dynamic Fade

Animates a view's current opacity to the given opacity.

```swift
.fade(_ opacity: Double)
```

### Rotate

There are three types of rotate animations:

##### X Axis, Y Axis, Z Axis 

The x, y, and z axis animation is a general purpose configuration.

```swift
.rotate(x: CGFloat, y: CGFloat, z: CGFloat)
```

##### Touch

A point and z axis animation would generally be used when a user triggers a touch or gesture event. 

```swift
.rotate(_ point: CGPoint, z: CGFloat)
```

##### 2D

A view's animation around the z axis creates a 2D perspective rotation.

```swift
.rotate(_ z: CGFloat)
```

### Size

Animates a view's size to the given size value.

```swift
.size(_ size: CGSize)
```

### Spring

You would typically use a spring animation to animate a view's position so that it appears to be pulled towards a target by a spring. The further the view is from the target, the greater the acceleration towards it is.

Spring allows control over physically based attributes such as the spring's damping and stiffness.

**stiffness** - The spring stiffness coefficient.

**damping** - Defines how the spring’s motion should be damped due to the forces of friction.

```swift
.spring(stiffness: CGFloat, damping: CGFloat)
```

### Border Color

```swift
.border(color: UIColor)
```

### Border Width

```swift
.border(width: CGFloat)
```

### Shadow Path

```swift
.shadow(path: CGPath)
```

### Shadow Color

```swift
.shadow(color: UIColor)
```

### Shadow Offset

```swift
.shadow(offset: CGSize)
```

### Shadow Opacity

```swift
.shadow(opacity: Float)
```

### Shadow Radius

```swift
.shadow(radius: CGFloat)
```

### Depth

```swift
.depth(offset: CGSize, opacity: Float, radius: CGFloat)
```

```swift
.depth(_ depth: (CGSize, Float, CGFloat))
```

### Position

```swift
.position(_ point: CGPoint)
```

### Scale

```swift
.scale(x: CGFloat, y: CGFloat, z: CGFloat)
```

```swift
.scale(_ xy: CGFloat)
```

### Spin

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

```swift
.translate(x: CGFloat, y: CGFloat, z: CGFloat)
```

```swift
.translate(_ point: CGPoint, z: CGFloat)
```

### zPosition

```swift
.zPosition(_ position: CGFloat)
```

### Delay

```swift
.delay(_ time: TimeInterval)
```

### Duration

```swift
.duration(_ time: TimeInterval)
```

### Timing Function

```swift
.timingFunction(_ timingFunction: CAMediaTimingFunction)
```

```swift
.timingFunction(type: CAMediaTimingFunctionType)
```

### Completion

```swift
.completion(_ execute: @escaping () -> Void)
```
