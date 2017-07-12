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

In the following section, you will learn the different animations and some very helpful tools to control time and complexity of an animation.

### Background Color

Animates a view's current background color to the given color.
	
```swift
.background(color: UIColor)
```

### Border Color

Animates a view's current border color to the given color.

```swift
.border(color: UIColor)
```

### Border Width

Animates a view's current border width to the given width.

```swift
.border(width: CGFloat)
```

### Corder Radius

Animates a view's current corner radius to the given radius.

```swift
.corner(radius: CGFloat)
```

### Transform

Animates a view's current transform (perspective, scale, rotate) to the given one.

```swift
.transform(_ transform: CATransform3D)
```

### Rotate

Rotation animations rotate a view or layer around a given axis using 360 degree intervals. For example, rotating 180 degrees will rotate the view a half interval around a given axis.

##### X Axis, Y Axis, Z Axis 

Animates a view's current rotation to the given x, y, and z values. The x, y, and z axis animation is a general purpose configuration.

```swift
.rotate(x: CGFloat, y: CGFloat, z: CGFloat)
```

##### Touch

Animates a view's current rotation to the given point and z value. A point and z axis animation would generally be used when a user triggers a touch or gesture event. 

```swift
.rotate(_ point: CGPoint, z: CGFloat)
```

##### 2D

Animates a view's rotation around the z axis, which is a 2D perspective.

```swift
.rotate(_ z: CGFloat)
```

### Spin

Spin animations rotate a view or layer around a given axis using full circle intervals. For example, rotating 0.5 will rotate the view a half interval around a given axis.

##### X Axis, Y Axis, Z Axis 

Animates a view's current spin to the given x, y, and z values. The x, y, and z axis animation is a general purpose configuration.

```swift
.spin(x: CGFloat, y: CGFloat, z: CGFloat)
```

##### Touch

Animates a view's current spin to the given point and z value. A point and z axis animation would generally be used when a user triggers a touch or gesture event.

```swift
.spin(_ point: CGPoint, z: CGFloat)
```

##### 2D

Animates a view's spin around the z axis, which is a 2D perspective.

```swift
.spin(_ z: CGFloat)
```

### Scale

Animates the view's current scale to the given x, y, and z scale values.

```swift
.scale(x: CGFloat, y: CGFloat, z: CGFloat)
```

Animates the view's current x & y scale to the given scale value.

```swift
.scale(_ xy: CGFloat)
```

### Translate

Animates a view equal to the distance given by the x, y, and z values.

```swift
.translate(x: CGFloat, y: CGFloat, z: CGFloat)
```

Animates a view equal to the distance given by a point and z value.

```swift
.translate(_ point: CGPoint, z: CGFloat)
```

### Position

Animates a view's current position to the given point.

```swift
.position(_ point: CGPoint)
```

### Fade

##### Fade In

Fades the view in during an animation.

```swift
.fadeIn
```

##### Fade Out

Fades the view out during an animation.

```swift
.fadeOut
```

##### Dynamic Fade

Animates a view's current opacity to the given one.

```swift
.fade(_ opacity: Double)
```

### Z Position

Animates a view's current zPosition to the given zPosition.

```swift
.zPosition(_ position: CGFloat)
```

### Size

Animates a view's current size to the given size.

```swift
.size(_ size: CGSize)
```

### Shadow Path

Animates a view's current shadow path to the given one.

```swift
.shadow(path: CGPath)
```

### Shadow Color

Animates a view's current shadow color to the given one.

```swift
.shadow(color: UIColor)
```

### Shadow Offset

Animates a view's current shadow offset to the given one.

```swift
.shadow(offset: CGSize)
```

If [Material](https://github.com/CosmicMind/Material) is being used, you can use the [Offset](https://github.com/CosmicMind/Material/blob/master/Sources/iOS/Offset.swift) type.

```swift
.shadow(offset: Offset)
```

### Shadow Opacity

Animates a view's current shadow opacity to the given one.

```swift
.shadow(opacity: Float)
```

### Shadow Radius

Animates a view's current shadow radius to the given one.

```swift
.shadow(radius: CGFloat)
```

### Depth

Animates the views shadow offset, opacity, and radius, using raw values.

```swift
.depth(offset: CGSize, opacity: Float, radius: CGFloat)
```

Animates the views shadow offset, opacity, and radius, using a tuple.

```swift
.depth(_ depth: (CGSize, Float, CGFloat))
```

If [Material](https://github.com/CosmicMind/Material) is being used, you can use the [Depth](https://github.com/CosmicMind/Material/blob/master/Sources/iOS/Depth.swift) enum or type.

Animates the views shadow offset, opacity, and radius, using a DepthPreset enum value.

```swift
.depth(_ preset: DepthPreset)
```

Animates the views shadow offset, opacity, and radius, using a Depth instance.

```swift
.depth(_ depth: Depth)
```

### Spring

You would typically use a spring animation to animate a view's position so that it appears to be pulled towards a target by a spring. The further the view is from the target, the greater the acceleration towards it is.

Spring allows control over physically based attributes such as the spring's damping and stiffness.

**stiffness** - The spring stiffness coefficient.

**damping** - Defines how the spring’s motion should be damped due to the forces of friction.

```swift
.spring(stiffness: CGFloat, damping: CGFloat)
```

### Duration

The duration of the view's animation. If a duration of 0 is used, the value will be converted to 0.01, to give a close to zero value.

```swift
.duration(_ time: TimeInterval)
```

### Delay

Delays the animation of a given view.

```swift
.delay(_ time: TimeInterval)
```

### Timing Function

Sets the view's timing function for the animation.

```swift
.timingFunction(_ timingFunction: CAMediaTimingFunction)
```

### Completion

Creates a completion block handler that is executed once the animation is done.

```swift
.completion(_ execute: @escaping () -> Void)
```

Another approach to using a completion handler is to pass in an Array of MotionAnimations and then add a callback handler to the end of the function call. For example:

```swift
view.animate([.delay(1), .duration(0.5), .translate(x: 50, y: 100), .background(color: Color.cyan.base)]) { [weak self] in
	// Do something, animation has completed.
}
```
