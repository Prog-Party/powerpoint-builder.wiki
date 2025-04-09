The `PowerPointBuilder` class provides functionality to build PowerPoint presentations programmatically. It allows developers to add slides, configure their content, and save the presentation to a file or stream. This class is designed for dynamic PowerPoint generation in .NET applications.

---

**Table of Contents**

| Method Name                                                                 | Function                                                                                                                              |
|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| [PowerPointBuilder Constructor](#powerpointbuilder-constructor)            | `public PowerPointBuilder(string? filePath = null, Stream? stream = null)`                                                           |
| [AddSlide](#addslide)                                                       | `public PowerPointBuilder AddSlide(Action<SlideBuilder>? slideAction = null, TemplateLayoutBuilder? layout = null, Slide? slide = null)` |
| [Build](#build)                                                             | `public void Build()`                                                                                                                |

---

# PowerPointBuilder Constructor

**Summary**

Initializes a new instance of the `PowerPointBuilder` class. One of the parameters `filePath` or `stream` must be provided.

**Parameters**

| Name     | Type          | Description                                                                                     |
|----------|---------------|-------------------------------------------------------------------------------------------------|
| filePath | `string?`     | The file path where the PowerPoint presentation will be saved.                                  |
| stream   | `Stream?`     | The stream to write the PowerPoint presentation to.                                             |

**Code Examples**

| Code                                                                                                   | Description                                                                                     | Image |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------|
| `new PowerPointBuilder("powerpoint.pptx")` | Save the file to a file location | |
| `new PowerPointBuilder(new MemoryStream())` | Save the file to a stream | |

---

# AddSlide

**Summary**

Adds a slide to the PowerPoint presentation. This method allows you to configure the slide using a `SlideBuilder`, apply a layout using a `TemplateLayoutBuilder`, or use an existing OpenXML `Slide`.

[See SlideBuilder documentation](https://github.com/Prog-Party/powerpoint-builder/wiki/SlideBuilder-Class)

**Parameters**

| Name         | Type                          | Description                                                                                     |
|--------------|-------------------------------|-------------------------------------------------------------------------------------------------|
| slideAction  | `Action<SlideBuilder>?`       | An optional action to configure the slide using a `SlideBuilder`.                              |
| layout       | `TemplateLayoutBuilder?`      | An optional layout to apply to the slide using a `TemplateLayoutBuilder`.                      |
| slide        | `Slide?`                      | An optional existing OpenXML `Slide` to use for the slide.                                     |

**Code Examples**

| Code                                                                                                   | Description                                                                                     | Image |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------|
| `.AddSlide(slide => slide)` | Add a slide and build it up yourself by adding slide parts | |
| `.AddSlide(layout: titleContentLayout, slideAction: slide => slide` | Add a slide with a specific layout, the first slide parts added are passed through to the layout | |
| `.AddSlide(slide: new DocumentFormat.OpenXml.Presentation.Slide()` | Have full control by adding a DocumentFormat OpenXml Slide | |

---

# Build

**Summary**

Builds the PowerPoint presentation and writes it to the specified file or stream. This method finalizes the presentation and saves it to the provided destination.

**Parameters**

This method does not take any parameters.

---


# Full working code Example

Create a simple PowerPoint with a predefined template.

 ```
new PowerPointBuilder("powerpoint.pptx")
    .AddSlide(layout: PowerPoint.Builder.Templates.TitleContentTemplate, slideAction: slide => slide
        .AddText(text => text.AddParagraph("My title"))
        .AddText(text => text.AddParagraph("My content")))
    .Build();
```
![image](https://github.com/user-attachments/assets/8319167f-2a60-45c5-b7a9-3cc7425ff753)
