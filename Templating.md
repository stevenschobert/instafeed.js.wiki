# Using custom templates with Instafeed

Instafeed uses mustache-style templates to produce HTML for your page. If you want to change the HTML Instafeed creates, you can provide your own template.

The default template is:

`<a href="{{link}}"><img title="{{caption}}" src="{{image}}" /></a>`

This produces a link pointing to the post on Instagram, containing the image, with the title set to the caption.

You can use the following templating tags:

- `{{image}}` The URL to the image (The first image of an album post, or the preview frame of a video)
- `{{type}}` One of either `image`, `video`, and `album`
- `{{link}}` The URL of the post on Instagram

You can also access any other attributes in the data, including any you add using the `transform` function, via the `model`. eg: `{{model.id}}` returns the post's ID.