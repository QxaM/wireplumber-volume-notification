# Wireplumber Volume Notification

This is a simple utility for sending notifications with currently set volume. Use it with your Window Compositor binding for volume change. Below example in SwayNC:

```
-bindsym XF86AudioRaiseVolume exec wpctl set-volume -l 1.0 @DEFAULT_AUDIO_SINK@ 5%+
+bindsym XF86AudioRaiseVolume exec wpctl set-volume -l 1.0 @DEFAULT_AUDIO_SINK@ 5%+ && wpvol

-bindsym XF86AudioLowerVolume exec wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
+bindsym XF86AudioLowerVolume exec wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%- && wpvol
```

## Installation

1. Save `wpvol` in PATH or run install.sh to do it automatically. 
2. Bind `wpvol` to volume setting binding in your window compositor - as shown above
3. Add any additional notification daemon - [as shown here for mako](https://github.com/emersion/mako/wiki/Volume-change-notification)
## Example

Below notification sent through Hyprland and mako with Catppuccin theming

![Example volume notification](./assets/example.png)
