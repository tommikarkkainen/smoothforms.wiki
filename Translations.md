# Translation basics

When you install smoothforms on your website, you get to define most of the text that the visitor sees. This is because most of the text strings come from the [Form JSON](https://github.com/tommikarkkainen/smoothforms/wiki/Form-JSON-files) file that you write, and those texts appear on the form exactly as you wrote them. Therefore, you can write the file in any language you want.

However, smoothforms also includes some texts that don't come from the Form JSON file. Validator errors (e.g. "Required field") are a typical example. smoothforms allows you to translate these as well.

## What can and cannot be translated?

As a rule of thumb: all text that is normally displayed to the website visitor can be translated. The only thing that cannot be translated are error messages arising from incorrectly formatted JSON files, invalid templates or configuration errors. Basically: if smoothforms is correctly configured and it is running in a correctly configured environment, everything that the visitor sees can be translated.

# How to choose a language

To choose a language, simply set the `lang` parameter in your Form JSON file. For example, setting `"lang": "fi"` will translate everything in Finnish. Omitting the `lang` parameter or setting it to `"default"` will display your form in English, the default language of smoothforms.

A translation file that matches your language selection must be located in the `lang/` directory. If this file is missing, smoothforms will throw a PHP notice and load the default language. For example, for Finnish, the translation file is `lang/fi.ini`.

# Creating and maintaining translations

As described above, each language needs an `.ini` file of its own. The easiest way to create one is to copy `lang/default.ini` into `lang/<languagecode>.ini` and translate the strings existing in the file. If you do translate smoothforms, it would be much appreciated if you could create a pull request of your new translation file so that others can enjoy it, too!

As smoothforms grows and is developed, new text strings may be added. These are always added to `lang/default.ini`. To maintain your translation, these new values should be translated as well. Your translation will not stop working, but any text not found in the translation file will simply be displayed in English.