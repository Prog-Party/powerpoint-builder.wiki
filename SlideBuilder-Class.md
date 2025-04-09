The `SlideBuilder` class provides functionality to add and customize PowerPoint slides. It allows you to add text and image elements, apply layout templates, and build slides with various configurations.

---

**Table of Contents**

| **Method**                                                                 | **Signature**                                                                 |
|----------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [AddText](#addtext)                                                        | `public SlideBuilder AddText(Action<TextBuilder>? action = null)`            |
| [AddImage](#addimage)                                                      | `public SlideBuilder AddImage(Action<ImageBuilder>? action = null)`          |

---

# AddText

**Summary**

Adds a text element to the slide. A text element consists of paragraphs with their own properties.

 **Parameters**

| **Name**  | **Type**               | **Description**                                                                 |
|-----------|------------------------|---------------------------------------------------------------------------------|
| `action`  | `Action<TextBuilder>?` | An optional action to configure the `TextBuilder`.                             |

 **Code Examples**

| **Code**                                                                                     | **Description**                                      | **Image** |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|-----------|
| `.AddText(text => text.AddParagraph("Hello World!"))` | Adds a single paragraph with the text "Hello World!" | ![image](https://github.com/user-attachments/assets/c66c9ed6-7049-4b61-af26-abc40d9d9145) |

---

# AddImage

 **Summary**

Adds an image element to the slide.

 Parameters

| **Name**  | **Type**               | **Description**                                                                 |
|-----------|------------------------|---------------------------------------------------------------------------------|
| `action`  | `Action<ImageBuilder>?` | An optional action to configure the `ImageBuilder`.                            |

 **Code Examples**

| **Code**                                                                                     | **Description**                                      | **Image** |
|----------------------------------------------------------------------------------------------|------------------------------------------------------|-----------|
| `.AddImage(image => image.SetImage(imageStream, ".jpg"))` | Adds an image from a file path | |
| `.AddImage(image => image.SetImage("lightbulb.jpg")` | Adds an image from a stream | ![image](https://github.com/user-attachments/assets/a518e8bd-4dd6-42eb-9be1-a22e48e27d49) |

---

# Full working code Example
```
new PowerPointBuilder("powerpoint.pptx")
   .AddSlide(layout: PowerPoint.Builder.Templates.TitleContentTemplate, slideAction: slide => slide
       .AddText(text => text.AddParagraph("My title"))
       .AddImage(image => image.SetImage("lightbulb.jpg")))
   .Build();
```
![image](https://github.com/user-attachments/assets/133f9e72-ade8-4eaf-b051-b7d7833d228e)
