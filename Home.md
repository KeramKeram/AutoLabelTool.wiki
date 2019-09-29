Welcome to the AutoLabelTool wiki!
## Short tutorial how too use script

Configuration file is called configuration.ini.
First we have InputFiles section. In this section we have configurations for files or dirs.

`[InputFiles]`
`Template: template.jpg`
`ImagesToPasteDir: examples`
`xmlTemplate: xmlTemplate.xml`
`className: test`

Parameters
* Template - Background file where we will input generated images.
* ImagesToPasteDir - From this  directory we will load all jpg files and then paste them to Template file(for every image we generate one file).
*  xmlTemplate - Xml template for Pascal VOC Format, do not change this.
* className - This tool was create to generate files compatible with ImageAi, className is not only label class name but name of the dir who is used during training process.

In OutputFiles section we have two parameters. 
* OutputFolder - Output folder for generated images(by script).
* pathToFileInMLProgram - This path is used by ML program to determine where image for train is. This path is write(path marker) in generated xml files.
* resizeRatio: 10 - We can scale output image.

In TemplateConfArea section we define rectangle area in background where we want to put augmented images. If area is bigger than augmented image we randomly chaining coordinates but image will be always in borders of area. 
