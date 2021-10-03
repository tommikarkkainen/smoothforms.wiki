Each form is described by a JSON file. The file describes the form, including the form fields, and where to send the form when done.

## JSON File Structure

A form saved as `forms/<formname>.json` will be available in the url `/<formname>/`. The file is formatted as follows:

```
{
  "formtitle": String, // the title of the form
  "formtemplate": String, // name of the template file (located in templates/ directory)
  "thankyoutemplate": String, // name of the template file for the "thank you" page
  "lang": String, // optional, two-letter code that identifies the language of the form. Fallback to English.
  "sendto": [], // array of email addresses to which the form will be sent
  "fields": [] // array of form field objects
}
```

Each form field is described as an object of the following structure. See the documentation for [form fields](https://github.com/tommikarkkainen/smoothforms/wiki/Form-fields) for more information.

```
{
  "name": String, // the name of the form field
  "label": String, // the label text of the field, visible to the user on the form
  "type": String, // valid HTML5 form field type OR "html" which allows arbitrary html to be displayed (enter HTML in value field)
  "value": String, // default value of the field
  "options": [{"value": String, "label": String}], // for option fields and radio buttons
  "validators": [] // (optional) array of validator objects
}
```
