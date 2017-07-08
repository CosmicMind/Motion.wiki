# Animations

Animations are not only beautiful to look at, they also tell the story of your application. Motion aims to give the building blocks necessary to create stunning animations without much effort. Motion's animation API will make maintenance a breeze and changes even easier. Simply pass in animation structs with configurable parameters. Take a look at the following available animations: 

## MotionAnimation

The basic setup of any animation is by accessing the **animate** method of a UIView or CALayer and pass in a list of MotionAnimation structs. MotionAnimation structs are configurable values that describe how to animate a property or group of properties. For example, changing the background color of a view while rotating 180 degrees would look like this in code: 

{% sample lang="swift" %}
```swift
let box = UIView(frame: CGRect(x: 0, y: 0, width: 100, height: 100))
box.backgroundColor = .blue
box.animate(.background(color: .red), .rotate(180), .delay(1)) 
```

In the above code example, a box view is created with a width of 100, height of 100, and an initial background color of blue. Following the general creation of the view, the *Motion animate* method is passed *MotionAnimation structs* that tell the view to animate to a red background color and rotate 180 degrees after a delay of 1 second. That's pretty much the general idea of creating animations. 

In the following section, you will learn the different animations and some very helpful tools to control time and complexity of the animation.

### Background Color

![Background Color](http://www.cosmicmind.com/motion/animations/background_color.gif)

#### Struct

{% sample lang="swift" %}
```swift
.background(color: UIColor)
```

### Corder Radius

![Corner Radius](http://www.cosmicmind.com/motion/animations/corner_radius.gif)

#### Struct

{% sample lang="swift" %}
```swift
.corner(radius: UIColor)
```

### Fade

![Fade](http://www.cosmicmind.com/motion/animations/fade.gif)

#### Struct

##### Fade In

View fades to 100% opacity.

{% sample lang="swift" %}
```swift
.fadeIn
```

##### Fade Out

View fades to 0% opacity.

{% sample lang="swift" %}
```swift
.fadeOut
```

##### Dynamic Fade

View fades to the given opacity.

{% sample lang="swift" %}
```swift
.fade(_ opacity: Double)
```

### Rotate

![Rotate](http://www.cosmicmind.com/motion/animations/rotate.gif)

#### Struct

{% sample lang="swift" %}
```swift
.rotate(x: CGFloat = 0, y: CGFloat = 0, z: CGFloat = 0)
```

```swift    
.rotate(_ point: CGPoint, z: CGFloat = 0)
```

```swift
.rotate(_ z: CGFloat)
```

### Size

![Size](http://www.cosmicmind.com/motion/animations/size.gif)

#### Struct

{% sample lang="swift" %}
```swift
.size(_ size: CGSize)
```

### Spring

![Spring](http://www.cosmicmind.com/motion/animations/spring.gif)

#### Struct

{% sample lang="swift" %}
```swift
.spring(stiffness: CGFloat, damping: CGFloat)
```

### Border Color

![Border Color](http://www.cosmicmind.com/motion/animations/border_color.gif)

#### Struct

{% sample lang="swift" %}
```swift
.border(color: UIColor)
```

### Border Width

![Border Width](http://www.cosmicmind.com/motion/animations/border_color.gif)

#### Struct

{% sample lang="swift" %}
```swift
.border(width: CGFloat)
```

### Depth

![Border Color & Border Width](http://www.cosmicmind.com/motion/animations/border_color.gif)

#### Struct

{% sample lang="swift" %}
```swift
.depth(offset: CGSize, opacity: Float, radius: CGFloat)
```

{% sample lang="swift" %}
```swift
.depth(_ depth: (CGSize, Float, CGFloat))
```

### Border Width

![Border Color & Border Width](http://www.cosmicmind.com/motion/animations/border_color.gif)

#### Struct

{% sample lang="swift" %}
```swift
.border(width: CGFloat)
```

### Border Width

![Border Color & Border Width](http://www.cosmicmind.com/motion/animations/border_color.gif)

#### Struct

{% sample lang="swift" %}
```swift
.border(width: CGFloat)
```








{% endmethod %}
![Depth](http://www.cosmicmind.com/motion/animations/depth.gif)