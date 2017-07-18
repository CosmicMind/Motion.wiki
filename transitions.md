# Transitions

Motion makes transitions easier for developers using a declarative layer built on top of Apple's transition APIs. A `motionIdentifier` is used to link a source and destination view within different view controllers, which tells Motion to animate from a source view to a destination view during a transition. 

* [Code Samples](https://github.com/CosmicMind/Samples/tree/development/Projects/Programmatic/TransitionsWithIdentifier)

| Match | Scale | Translate | Rotate | Arc |
| --- | --- | --- | --- | --- |
| ![Match](http://www.cosmicmind.com/motion/transition_identifier/match.gif) | ![Scale](http://www.cosmicmind.com/motion/transition_identifier/scale.gif) | ![Translate](http://www.cosmicmind.com/motion/transition_identifier/translate.gif) | ![Rotate](http://www.cosmicmind.com/motion/transition_identifier/rotate.gif) | ![Arc](http://www.cosmicmind.com/motion/transition_identifier/arc.gif) |

## Transitions

Motion transitions a source view to a destination view using a linking identifier property named `motionIdentifier` that is available on all views. Animations may be added to views during a transition using the **transition** method available on all views. The *transition* method accepts MotionTransition structs that configure the view's animation. 

For example: 

#### View Controller 1

```swift
orangeView.motionIdentifier = "foo"
greyView.motionIdentifier = "bar"
```

#### View Controller 2

```swift
isMotionEnabled = true
orangeView.motionIdentifier = "foo"
greyView.motionIdentifier = "bar"
greyView.transition(.translate(x: -100))
```

## UINavigationController, UITabBarController, and UIViewController transitions

Motion offers default transitions that may be used by UINavigationControllers, UITabBarControllers, and presenting UIViewControllers. For example, to set a zoom transition:

```swift
class AppNavigationController: UINavigationController {
    open override func viewDidLoad() {
        super.viewDidLoad()
        isMotionEnabled = true
        motionNavigationTransitionType = .zoom
    }
}
```

To add an automatic reverse transition, use the `autoReverse` enum value:

```swift
motionNavigationTransitionType = .autoReverse(presenting: .zoom)
```

* [Code Samples](https://github.com/CosmicMind/Samples/tree/development/Projects/Programmatic/Transitions)

| Push | Slide | ZoomSlide | Cover | Page | Fade | Zoom |
| --- | --- | --- | --- | --- | --- | --- |
| ![Push](http://www.cosmicmind.com/motion/transitions/push.gif)  | ![Slide](http://www.cosmicmind.com/motion/transitions/slide.gif)| ![Zoom Slide](http://www.cosmicmind.com/motion/transitions/zoom_slide.gif) | ![Cover](http://www.cosmicmind.com/motion/transitions/cover.gif) | ![Page](http://www.cosmicmind.com/motion/transitions/page_in.gif) | ![Fade](http://www.cosmicmind.com/motion/transitions/fade.gif) | ![Zoom](http://www.cosmicmind.com/motion/transitions/zoom.gif)|
