
## Description
blueimp Gallery is a touch-enabled, responsive and customizable image and video gallery, carousel and lightbox, optimized for both mobile and desktop web browsers.
It features swipe, mouse and keyboard navigation, transition effects, slideshow functionality, fullscreen support and on-demand content loading and can be extended to display additional content types.
## Setup
**Lightbox setup**

Copy the css, img and js directories to your website.

Include the Gallery stylesheet in the head section of your webpage:
```HTML
<link rel="stylesheet" href="css/blueimp-gallery.min.css">
```
Add the following HTML snippet with the Gallery widget to the body of your webpage:

<!-- The Gallery as lightbox dialog, should be a child element of the document body -->
```HTML
<div id="blueimp-gallery" class="blueimp-gallery">
    <div class="slides"></div>
    <h3 class="title"></h3>
    <a class="prev">?</a>
    <a class="next">?</a>
    <a class="close">?</a>
    <a class="play-pause"></a>
    <ol class="indicator"></ol>
</div>
```
Include the Gallery script at the bottom of the body of your webpage:
```HTML
<script src="js/blueimp-gallery.min.js"></script>
```
Create a list of links to image files, optionally with enclosed thumbnails and add them to the body of your webpage, before including the Gallery script:
```HTML
<div id="links">
    <a href="images/banana.jpg" title="Banana">
        <img src="images/thumbnails/banana.jpg" alt="Banana">
    </a>
    <a href="images/apple.jpg" title="Apple">
        <img src="images/thumbnails/apple.jpg" alt="Apple">
    </a>
    <a href="images/orange.jpg" title="Orange">
        <img src="images/thumbnails/orange.jpg" alt="Orange">
    </a>
</div>
```
Add the following JavaScript code after including the Gallery script, to display the images in the Gallery lightbox on click of the links:
```HTML
<script>
document.getElementById('links').onclick = function (event) {
    event = event || window.event;
    var target = event.target || event.srcElement,
        link = target.src ? target.parentNode : target,
        options = {index: link, event: event},
        links = this.getElementsByTagName('a');
    blueimp.Gallery(links, options);
};
</script>
```
**Controls**

To initialize the Gallery with visible controls, add the CSS class blueimp-gallery-controls to the Gallery widget:
```HTML
<div id="blueimp-gallery" class="blueimp-gallery blueimp-gallery-controls">
    <div class="slides"></div>
    <h3 class="title"></h3>
    <a class="prev">?</a>
    <a class="next">?</a>
    <a class="close">?</a>
    <a class="play-pause"></a>
    <ol class="indicator"></ol>
</div>
```
**Carousel setup**

To display the images in an inline carousel instead of a lightbox, follow the lightbox setup and add the CSS class blueimp-gallery-carousel to the Gallery widget and remove the child element with the close class, or add a new Gallery widget with a different id to your webpage:
```HTML
<!-- The Gallery as inline carousel, can be positioned anywhere on the page -->
<div id="blueimp-gallery-carousel" class="blueimp-gallery blueimp-gallery-carousel">
    <div class="slides"></div>
    <h3 class="title"></h3>
    <a class="prev">?</a>
    <a class="next">?</a>
    <a class="play-pause"></a>
    <ol class="indicator"></ol>
</div>
```
Add the following JavaScript code after including the Gallery script to initialize the carousel:
```HTML
<script>
blueimp.Gallery(
    document.getElementById('links').getElementsByTagName('a'),
    {
        container: '#blueimp-gallery-carousel',
        carousel: true
    }
);
</script>
```

## Using Blueimp gallery (Options)

### Default options
The following are the default options set by the core Gallery library:

```js
var options = {
    // The Id, element or querySelector of the gallery widget:
    container: '#blueimp-gallery',
    // The tag name, Id, element or querySelector of the slides container:
    slidesContainer: 'div',
    // The tag name, Id, element or querySelector of the title element:
    titleElement: 'h3',
    // The class to add when the gallery is visible:
    displayClass: 'blueimp-gallery-display',
    // The class to add when the gallery controls are visible:
    controlsClass: 'blueimp-gallery-controls',
    // The class to add when the gallery only displays one element:
    singleClass: 'blueimp-gallery-single',
    // The class to add when the left edge has been reached:
    leftEdgeClass: 'blueimp-gallery-left',
    // The class to add when the right edge has been reached:
    rightEdgeClass: 'blueimp-gallery-right',
    // The class to add when the automatic slideshow is active:
    playingClass: 'blueimp-gallery-playing',
    // The class for all slides:
    slideClass: 'slide',
    // The slide class for loading elements:
    slideLoadingClass: 'slide-loading',
    // The slide class for elements that failed to load:
    slideErrorClass: 'slide-error',
    // The class for the content element loaded into each slide:
    slideContentClass: 'slide-content',
    // The class for the "toggle" control:
    toggleClass: 'toggle',
    // The class for the "prev" control:
    prevClass: 'prev',
    // The class for the "next" control:
    nextClass: 'next',
    // The class for the "close" control:
    closeClass: 'close',
    // The class for the "play-pause" toggle control:
    playPauseClass: 'play-pause',
    // The list object property (or data attribute) with the object type:
    typeProperty: 'type',
    // The list object property (or data attribute) with the object title:
    titleProperty: 'title',
    // The list object property (or data attribute) with the object URL:
    urlProperty: 'href',
    // The list object property (or data attribute) with the object srcset URL(s):
    srcsetProperty: 'urlset',
    // The gallery listens for transitionend events before triggering the
    // opened and closed events, unless the following option is set to false:
    displayTransition: true,
    // Defines if the gallery slides are cleared from the gallery modal,
    // or reused for the next gallery initialization:
    clearSlides: true,
    // Defines if images should be stretched to fill the available space,
    // while maintaining their aspect ratio (will only be enabled for browsers
    // supporting background-size="contain", which excludes IE < 9).
    // Set to "cover", to make images cover all available space (requires
    // support for background-size="cover", which excludes IE < 9):
    stretchImages: false,
    // Toggle the controls on pressing the Return key:
    toggleControlsOnReturn: true,
    // Toggle the controls on slide click:
    toggleControlsOnSlideClick: true,
    // Toggle the automatic slideshow interval on pressing the Space key:
    toggleSlideshowOnSpace: true,
    // Navigate the gallery by pressing left and right on the keyboard:
    enableKeyboardNavigation: true,
    // Close the gallery on pressing the ESC key:
    closeOnEscape: true,
    // Close the gallery when clicking on an empty slide area:
    closeOnSlideClick: true,
    // Close the gallery by swiping up or down:
    closeOnSwipeUpOrDown: true,
    // Emulate touch events on mouse-pointer devices such as desktop browsers:
    emulateTouchEvents: true,
    // Stop touch events from bubbling up to ancestor elements of the Gallery:
    stopTouchEventsPropagation: false,
    // Hide the page scrollbars:
    hidePageScrollbars: true,
    // Stops any touches on the container from scrolling the page:
    disableScroll: true,
    // Carousel mode (shortcut for carousel specific options):
    carousel: false,
    // Allow continuous navigation, moving from last to first
    // and from first to last slide:
    continuous: true,
    // Remove elements outside of the preload range from the DOM:
    unloadElements: true,
    // Start with the automatic slideshow:
    startSlideshow: false,
    // Delay in milliseconds between slides for the automatic slideshow:
    slideshowInterval: 5000,
    // The starting index as integer.
    // Can also be an object of the given list,
    // or an equal object with the same url property:
    index: 0,
    // The number of elements to load around the current index:
    preloadRange: 2,
    // The transition speed between slide changes in milliseconds:
    transitionSpeed: 400,
    // The transition speed for automatic slide changes, set to an integer
    // greater 0 to override the default transition speed:
    slideshowTransitionSpeed: undefined,
    // The event object for which the default action will be canceled
    // on Gallery initialization (e.g. the click event to open the Gallery):
    event: undefined,
    // Callback function executed when the Gallery is initialized.
    // Is called with the gallery instance as "this" object:
    onopen: undefined,
    // Callback function executed when the Gallery has been initialized
    // and the initialization transition has been completed.
    // Is called with the gallery instance as "this" object:
    onopened: undefined,
    // Callback function executed on slide change.
    // Is called with the gallery instance as "this" object and the
    // current index and slide as arguments:
    onslide: undefined,
    // Callback function executed after the slide change transition.
    // Is called with the gallery instance as "this" object and the
    // current index and slide as arguments:
    onslideend: undefined,
    // Callback function executed on slide content load.
    // Is called with the gallery instance as "this" object and the
    // slide index and slide element as arguments:
    onslidecomplete: undefined,
    // Callback function executed when the Gallery is about to be closed.
    // Is called with the gallery instance as "this" object:
    onclose: undefined,
    // Callback function executed when the Gallery has been closed
    // and the closing transition has been completed.
    // Is called with the gallery instance as "this" object:
    onclosed: undefined
};
```

### Event callbacks
Event callbacks can be set as function properties of the options object passed
to the Gallery initialization function:

```js
var gallery = blueimp.Gallery(
    linkList,
    {
        onopen: function () {
            // Callback function executed when the Gallery is initialized.
        },
        onopened: function () {
            // Callback function executed when the Gallery has been initialized
            // and the initialization transition has been completed.
        },
        onslide: function (index, slide) {
            // Callback function executed on slide change.
        },
        onslideend: function (index, slide) {
            // Callback function executed after the slide change transition.
        },
        onslidecomplete: function (index, slide) {
            // Callback function executed on slide content load.
        },
        onclose: function () {
            // Callback function executed when the Gallery is about to be closed.
        },
        onclosed: function () {
            // Callback function executed when the Gallery has been closed
            // and the closing transition has been completed.
        }
    }
);
```

### Carousel options
If the **carousel** option is **true**, the following options are set to
different default values:

```js
var carouselOptions = {
    hidePageScrollbars: false,
    toggleControlsOnReturn: false,
    toggleSlideshowOnSpace: false,
    enableKeyboardNavigation: false,
    closeOnEscape: false,
    closeOnSlideClick: false,
    closeOnSwipeUpOrDown: false,
    disableScroll: false,
    startSlideshow: true
};
```

The options object passed to the Gallery function extends the default options
and also those options set via **carousel** mode.

### Indicator options
The following are the additional default options set for the slide position
indicator:

```js
var indicatorOptions = {
    // The tag name, Id, element or querySelector of the indicator container:
    indicatorContainer: 'ol',
    // The class for the active indicator:
    activeIndicatorClass: 'active',
    // The list object property (or data attribute) with the thumbnail URL,
    // used as alternative to a thumbnail child element:
    thumbnailProperty: 'thumbnail',
    // Defines if the gallery indicators should display a thumbnail:
    thumbnailIndicators: true
};
```

### Fullscreen options
The following are the additional default options set for the fullscreen mode:

```js
var fullscreenOptions = {
    // Defines if the gallery should open in fullscreen mode:
    fullScreen: false
};
```

### Video options

#### Video factory options
The following are the additional default options set for the video factory:

```js
var videoFactoryOptions = {
    // The class for video content elements:
    videoContentClass: 'video-content',
    // The class for video when it is loading:
    videoLoadingClass: 'video-loading',
    // The class for video when it is playing:
    videoPlayingClass: 'video-playing',
    // The list object property (or data attribute) for the video poster URL:
    videoPosterProperty: 'poster',
    // The list object property (or data attribute) for the video sources array:
    videoSourcesProperty: 'sources'
};
```
#### YouTube options
Options for [YouTube](https://www.youtube.com/) videos:

```js
var youTubeOptions = {
    // The list object property (or data attribute) with the YouTube video id:
    youTubeVideoIdProperty: 'youtube',
    // Optional object with parameters passed to the YouTube video player:
    // https://developers.google.com/youtube/player_parameters
    youTubePlayerVars: undefined,
    // Require a click on the native YouTube player for the initial playback:
    youTubeClickToPlay: true
};
```

#### Vimeo options
Options for [Vimeo](https://vimeo.com/) videos:

```js
var vimeoOptions = {
    // The list object property (or data attribute) with the Vimeo video id:
    vimeoVideoIdProperty: 'vimeo',
    // The URL for the Vimeo video player, can be extended with custom parameters:
    // https://developer.vimeo.com/player/embedding
    vimeoPlayerUrl: '//player.vimeo.com/video/VIDEO_ID?api=1&player_id=PLAYER_ID',
    // The prefix for the Vimeo video player ID:
    vimeoPlayerIdPrefix: 'vimeo-player-',
    // Require a click on the native Vimeo player for the initial playback:
    vimeoClickToPlay: true
};
```

### Container and element options
The widget **container** option can be set as id string (with "#" as prefix) or
element node, so the following are equivalent:

```js
var options = {
    container: '#blueimp-gallery'
};
```

```js
var options = {
    container: document.getElementById('blueimp-gallery')
};
```

The **slidesContainer**, **titleElement** and **indicatorContainer** options can
also be defined using a tag name, which selects the first tag of this kind found
inside of the widget container:

```js
var options = {
    slidesContainer: 'div',
    titleElement: 'h3',
    indicatorContainer: 'ol'
};
```

It is also possible to define the container and element options with a more
complex
[querySelector](https://developer.mozilla.org/en-US/docs/Web/API/document.querySelector),
which is supported by IE8+ and all modern web browsers.

If the helper script is replaced with [jQuery](https://jquery.com/),
the container and element options can be any valid jQuery selector.

### Property options
The options ending with "Property" define how the properties of each link
element are accessed.  
For example, the **urlProperty** is by default set to **href**. This allows to
define link elements with **href** or **data-href** attributes:

```html
<div id="links">
    <a href="images/banana.jpg">Banana</a>
    <a data-href="images/apple.jpg">Apple</a>
</div>
```

If the links are passed as JavaScript array, it is also possible to define
nested property names, by using the native JavaScript accessor syntax for the
property string:

```js
blueimp.Gallery(
    [
        {
            data: {urls: ['https://example.org/images/banana.jpg']}
        },
        {
            data: {urls: ['https://example.org/images/apple.jpg']}
        }
    ],
    {
        urlProperty: 'data.urls[0]'
    }
);
```

## API

### Initialization
The blueimp Gallery can be initialized by simply calling it as a function with
an array of links as first argument and an optional options object as second
argument:

```js
var gallery = blueimp.Gallery(links, options);
```

The links array can be a list of URL strings or a list of objects with URL
properties:

```js
var gallery = blueimp.Gallery([
    'https://example.org/images/banana.jpg',
    'https://example.org/images/apple.jpg',
    'https://example.org/images/orange.jpg'
]);
```

```js
var gallery = blueimp.Gallery([
    {
        title: 'Banana',
        href: 'https://example.org/images/banana.jpg',
        type: 'image/jpeg',
        thumbnail: 'https://example.org/thumbnails/banana.jpg'
    },
    {
        title: 'Apple',
        href: 'https://example.org/images/apple.jpg',
        type: 'image/jpeg',
        thumbnail: 'https://example.org/thumbnails/apple.jpg'
    }
]);
```

The URL property name defined by each list object can be configured via the
**urlProperty** option. By default, it is set to **href**, which allows to pass
a list of HTML link elements as first argument.

For images, the **thumbnail** property defines the URL of the image thumbnail,
which is used for the indicator navigation displayed at the bottom of the
Gallery, if the controls are visible.

The object returned by executing the Gallery function (the **gallery** variable
in the example code above) is a new instance of the Gallery and allows to access
the public [API methods](#api-methods) provided by the Gallery.  
The Gallery initialization function returns **false** if the given list was
empty, the Gallery widget is missing, or the browser doesn't pass the
functionality test.

### API methods
The Gallery object returned by executing the Gallery function provides the
following public API methods:

```js
// Return the current slide index position:
var pos = gallery.getIndex();

// Return the total number of slides:
var count = gallery.getNumber();

// Move to the previous slide:
gallery.prev();

// Move to the next slide:
gallery.next();

// Move to the given slide index with the (optional) given duraction speed in milliseconds:
gallery.slide(index, duration);

// Start an automatic slideshow with the given interval in milliseconds (optional):
gallery.play(interval);

// Stop the automatic slideshow:
gallery.pause();

// Add additional slides after Gallery initialization:
gallery.add(list);

// Close and deinitialize the Gallery:
gallery.close();
```

### Videos

#### HTML5 video player

The Gallery can be initialized with a list of videos instead of images, or a
combination of both:

```js
blueimp.Gallery([
    {
        title: 'Fruits',
        href: 'https://example.org/videos/fruits.mp4',
        type: 'video/mp4',
        poster: 'https://example.org/images/fruits.jpg'
    },
    {
        title: 'Banana',
        href: 'https://example.org/images/banana.jpg',
        type: 'image/jpeg',
        thumbnail: 'https://example.org/thumbnails/banana.jpg'
    }
]);
```

The Gallery uses the **type** property to determine the content type of the
object to display.  
If the type property is empty or doesn't exist, the default type **image** is
assumed.  
Objects with a video type will be displayed in a
[HTML5 video element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)
if the browser supports the video content type.

For videos, the **poster** property defines the URL of the poster image to
display, before the video is started.

#### Multiple video sources
To provide multiple video formats, the **sources** property of a list object can
be set to an array of objects with **href** and **type** properties for each
video source. The first video format in the list that the browser can play will
be displayed:

```js
blueimp.Gallery([
    {
        title: 'Fruits',
        type: 'video/*',
        poster: 'https://example.org/images/fruits.jpg',
        sources: [
            {
                href: 'https://example.org/videos/fruits.mp4',
                type: 'video/mp4'
            },
            {
                href: 'https://example.org/videos/fruits.ogg',
                type: 'video/ogg'
            }
        ]
    }
]);
```

It is also possible to define the video sources as data-attribute on a link
element in [JSON](https://developer.mozilla.org/en-US/docs/JSON) array format:

```html
<div id="links">
    <a
        href="https://example.org/videos/fruits.mp4"
        title="Fruits"
        type="video/mp4"
        data-poster="https://example.org/images/fruits.jpg"
        data-sources='[{"href": "https://example.org/videos/fruits.mp4", "type": "video/mp4"}, {"href": "https://example.org/videos/fruits.ogg", "type": "video/ogg"}]'
    >Fruits</a>
</div>
```

#### YouTube
The Gallery can display [YouTube](https://www.youtube.com/) videos for Gallery
items with a **type** of **text/html** and a **youtube** property
(configurable via [YouTube options](#youtube-options)) with the YouTube
video-ID:

```js
blueimp.Gallery([
    {
        title: 'A YouYube video',
        href: 'https://www.youtube.com/watch?v=VIDEO_ID',
        type: 'text/html',
        youtube: 'VIDEO_ID',
        poster: 'https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg'
    },
    {
        title: 'Banana',
        href: 'https://example.org/images/banana.jpg',
        type: 'image/jpeg',
        thumbnail: 'https://example.org/thumbnails/banana.jpg'
    }
]);
```

If the `href` and `poster` properties are undefined, they are set automatically
based on the video ID.

Please note that the Gallery YouTube integration requires a browser with
[postMessage](https://developer.mozilla.org/en-US/docs/Web/API/window.postMessage)
support, which excludes IE7.

#### Vimeo
The Gallery can display [Vimeo](https://vimeo.com/) videos for Gallery items
with a **type** of **text/html** and a **vimeo** property
(configurable via [Vimeo options](#vimeo-options)) with the Vimeo video-ID:

```js
blueimp.Gallery([
    {
        title: 'A Vimeo video',
        href: 'https://vimeo.com/VIDEO_ID',
        type: 'text/html',
        vimeo: 'VIDEO_ID',
        poster: 'https://secure-b.vimeocdn.com/ts/POSTER_ID.jpg'
    },
    {
        title: 'Banana',
        href: 'https://example.org/images/banana.jpg',
        type: 'image/jpeg',
        thumbnail: 'https://example.org/thumbnails/banana.jpg'
    }
]);
```

If the `href` property is undefined, it is set automatically based on the
video ID.

Please note that the Gallery Vimeo integration requires a browser with
[postMessage](https://developer.mozilla.org/en-US/docs/Web/API/window.postMessage)
support, which excludes IE7.

### Additional Gallery elements
It is possible to add additional elements to the Gallery widget, e.g. a
description label.

First, add the desired HTML element to the Gallery widget:

```html
<div id="blueimp-gallery" class="blueimp-gallery">
    <div class="slides"></div>
    <h3 class="title"></h3>
    <!-- The placeholder for the description label: -->
    <p class="description"></p>
    <a class="prev">?</a>
    <a class="next">?</a>
    <a class="close">?</a>
    <a class="play-pause"></a>
    <ol class="indicator"></ol>
</div>
```

Next, add the desired element styles to your CSS file:

```css
.blueimp-gallery > .description {
  position: absolute;
  top: 30px;
  left: 15px;
  color: #fff;
  display: none;
}
.blueimp-gallery-controls > .description {
  display: block;
}
```

Then, add the additional element information to each of your links:

```html
<div id="links">
    <a href="images/banana.jpg" title="Banana" data-description="This is a banana.">Banana</a>
    <a href="images/apple.jpg" title="Apple" data-description="This is an apple.">Apple</a>
</div>
```

Finally, initialize the Gallery with an onslide callback option, to set the
element content based on the information from the current link:

```js
blueimp.Gallery(
    document.getElementById('links'),
    {
        onslide: function (index, slide) {
            var text = this.list[index].getAttribute('data-description'),
                node = this.container.find('.description');
            node.empty();
            if (text) {
                node[0].appendChild(document.createTextNode(text));
            }
        }
    }
);
```

### Additional content types
By extending the Gallery prototype with new factory methods, additional content
types can be displayed.  By default, blueimp Gallery provides the
**imageFactory** and **videoFactory** methods for **image** and **video**
content types respectively.  

The Gallery uses the **type** property of each content object to determine which
factory method to use.  The **type** defines the
[Internet media type](https://en.wikipedia.org/wiki/Internet_media_type) of the
content object and is composed of two or more parts: A type, a subtype, and zero
or more optional parameters, e.g. **text/html; charset=UTF-8** for an HTML
document with UTF-8 encoding.  
The main type (the string in front of the slash, **text** in the example above)
is concatenated with the string **Factory** to create the factory method name,
e.g. **textFactory**.

#### Example HTML text factory implementation
Please note that the textFactory script has to be included after the core
Gallery script, but before including the [YouTube](#youtube) and [Vimeo](#vimeo)
integration plugins, which extend the textFactory implementation to handle
YouTube and Vimeo video links.

Please also note that although blueimp Gallery doesn't require
[jQuery](https://jquery.com/), the following example uses it for convenience.

Extend the Gallery prototype with the **textFactory** method:

```js
blueimp.Gallery.prototype.textFactory = function (obj, callback) {
    var $element = $('<div>')
            .addClass('text-content')
            .attr('title', obj.title);
    $.get(obj.href)
        .done(function (result) {
            $element.html(result);
            callback({
                type: 'load',
                target: $element[0]
            });
        })
        .fail(function () {
            callback({
                type: 'error',
                target: $element[0]
            });
        });
    return $element[0];
};
```

Next, add the **text-content** class to the Gallery CSS:

```css
.blueimp-gallery > .slides > .slide > .text-content {
    overflow: auto;
    margin: 60px auto;
    padding: 0 60px;
    max-width: 920px;
    text-align: left;
}
```

With the previous changes in place, the Gallery can now handle HTML content
types:

```js
blueimp.Gallery([
    {
        title: 'Noodle soup',
        href: 'https://example.org/text/noodle-soup.html',
        type: 'text/html'
    },
    {
        title: 'Tomato salad',
        href: 'https://example.org/text/tomato-salad.html',
        type: 'text/html'
    }
]);
```
## Example Screen

Carousel image gallery
<a data-flickr-embed="true" data-context="true"  href="https://www.flickr.com/photos/144370442@N02/29948810303/in/dateposted-public/" title="Screen Shot 2559-10-26 at 11.28.52 PM"><img src="https://c8.staticflickr.com/9/8616/29948810303_1d6ea8177f_b.jpg" width="751" height="426" alt="Screen Shot 2559-10-26 at 11.28.52 PM"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

Carousel video gallery
<a data-flickr-embed="true" data-context="true"  href="https://www.flickr.com/photos/144370442@N02/30465679312/in/dateposted-public/" title="Screen Shot 2559-10-26 at 11.29.02 PM"><img src="https://c1.staticflickr.com/6/5644/30465679312_22a8e3430b_b.jpg" width="749" height="426" alt="Screen Shot 2559-10-26 at 11.29.02 PM"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

Lightbox image gallery
<a data-flickr-embed="true" data-context="true"  href="https://www.flickr.com/photos/144370442@N02/29950790564/in/dateposted-public/" title="Screen Shot 2559-10-26 at 11.29.27 PM"><img src="https://c5.staticflickr.com/6/5787/29950790564_9d3d8c8da4_b.jpg" width="752" height="751" alt="Screen Shot 2559-10-26 at 11.29.27 PM"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

## Sample code

```HTML
<div id="blueimp-gallery-3038" class="blueimp-gallery blueimp-gallery-carousel blueimp-gallery-display blueimp-gallery-playing blueimp-gallery-controls" data-continuous="false" style="display: block;">
    <div class="slides" style="width: 6069px;">
    <div class="slide" data-index="0" style="width: 867px; left: 0px; transition-duration: 400ms; transform: translate(-867px, 0px) translateZ(0px);"></div>
    <div class="slide" data-index="1" style="width: 867px; left: -867px; transition-duration: 400ms; transform: translate(-867px, 0px) translateZ(0px);">
    	<img draggable="false" src="http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file0001735386118.jpg?w=1000&amp;h=750&amp;mode=max" class="slide-content"></div>
    <div class="slide" data-index="2" style="width: 867px; left: -1734px; transition-duration: 400ms; transform: translate(-867px, 0px) translateZ(0px);">
    	<img draggable="false" title="Piano Guys" src="http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file1561246251481.jpg?w=1000&amp;h=750&amp;mode=max" class="slide-content"></div>
    <div class="slide" data-index="3" style="width: 867px; left: -2601px; transition-duration: 400ms; transform: translate(0px, 0px) translateZ(0px);">
    	<img draggable="false" title="Aurora Borealis" src="http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file2961342149502.jpg?w=1000&amp;h=750&amp;mode=max" class="slide-content"></div>
    <div class="slide" data-index="4" style="width: 867px; left: -3468px; transition-duration: 0ms; transform: translate(867px, 0px) translateZ(0px);">
    	<img draggable="false" src="http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file3251255366828.jpg?w=1000&amp;h=750&amp;mode=max" class="slide-content"></div>
    <div class="slide" data-index="5" style="width: 867px; left: -4335px; transition-duration: 400ms; transform: translate(-867px, 0px) translateZ(0px);">
    	<img draggable="false" title="This one is red" src="http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file7561294493011.jpg?w=1000&amp;h=750&amp;mode=max" class="slide-content"></div>
    <div class="slide" data-index="6" style="width: 867px; left: -5202px; transition-duration: 400ms; transform: translate(-867px, 0px) translateZ(0px);"></div></div>
    <h3 class="title">Aurora Borealis</h3>
    <a class="prev">?</a>
    <a class="next">?</a>
    <a class="play-pause"></a>
    <ol class="indicator">
    <li title="This might be rye 2" data-index="0" class="" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file0001637922945.jpg?w=50&amp;h=50&amp;mode=crop&quot;);"></li>
    <li data-index="1" class="" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file0001735386118.jpg?w=50&amp;h=50&amp;mode=crop&quot;);"></li>
    <li title="Piano Guys" data-index="2" class="" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file1561246251481.jpg?w=50&amp;h=50&amp;mode=crop&quot;);"></li>
    <li title="Aurora Borealis" data-index="3" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file2961342149502.jpg?w=50&amp;h=50&amp;mode=crop&quot;);" class="active"></li>
    <li data-index="4" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file3251255366828.jpg?w=50&amp;h=50&amp;mode=crop&quot;);" class=""></li>
    <li title="This one is red" data-index="5" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/file7561294493011.jpg?w=50&amp;h=50&amp;mode=crop&quot;);" class=""></li>
    <li title="blow it away..." data-index="6" style="background-image: url(&quot;http://2sxc.org/App-Demos/adam/blueimp%20Gallery/kBlTi7EW70eEacfL5NkuyQ/Images/IGP2768W.jpg?w=50&amp;h=50&amp;mode=crop&quot;);" class=""></li></ol>
</div>
```
[View example click here!!](http://2sxc.org/dnn-app-demos/en/Apps/blueimp-Gallery)

## Reference 
- [blueimp Gallery](https://github.com/blueimp/Gallery/blob/master/README.md#desktop-browsers)
- [blueimp Gallery App (v2) for DNN](http://2sxc.org/dnn-app-demos/en/Apps/blueimp-Gallery)