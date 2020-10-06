Welcome to the svyCapture wiki!

# Introduction
svyCapture is a simple service to capture screenshots and audio from browser to a callback method executing on the server.

Table of contents
* [svycapture-screen API](#svycapture-screen)

# svycapture-screen API

| Method | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| [capture](#capture) | className:string, callback:Function | | Executes screen-capture using canvas |
| [captureViaDisplayMedia](#captureViaDisplayMedia) | callback:Function | | Executes screen-capture using display media |


## capture

Executes screen-capture using canvas to html approach.

**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| string| className| The callback key. | Optional|
| Function| callback| The function will be called and given screenshot data | Required|

**Returns** void

## captureViaDisplayMedia

Executes screen-capture using display media API.
**Params**

| Type   | Name  | Description           | Required |
| :----- |:------| :--------------------| :---------- |
| Function| callback| The function will be called and given screenshot data | Required|

**Returns** void

### example
```javascript
function onAction(event) {
	plugins.svycaptureScreen.capture(null, getImage);
}

function getImage(img) {
        //do something with b64 image data.
        var img_data = '<img src="'+img+'"/>';
}

```