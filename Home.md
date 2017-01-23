Welcome to the gridder wiki!

# Requirements

This plugin requires jQuery version >= 2. Tested with v2.1.3.

# Options

## Main

### expander _default: .gridder-expander_

Expander selector.

## Templates

### gridderContent 

The outer gridder content element. Default: `<li class="gridder-show"></li>`

### showNavTemplate

Template for the navigation links. Default:

    <div class="gridder-navigation">
         <a href="#" class="gridder-close">{{closeText}}</a>
         <a href="#" class="gridder-nav prev">{{prevText}}</a>
         <a href="#" class="gridder-nav next">{{nextText}}</a>
    </div>

## Boolean

### debug _default: false_

Enables debug mode. If enabled, sends some info to browser console.

### scroll _default: true_

Wether to scroll to the opened element (true, default) or not (false).

### showNav _default: true_

Wether to show navigation links (true, default) or not (false).

## Numeric

### scrollOffset _default: 0_

If **scroll** is enabled, you may add an offset to the scroll position.

## Animation

### animationSpeed _default: 'slow'_

### animationEasing _default: 'easeInOutExpo'