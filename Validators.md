# What are validators?

Validators are used to make sure that the user has entered an acceptabe value. For example, if you were creating a contact form and you wanted the user to enter an email address, you would probably add an `email` validator to the form field to make sure that the user enters a valid email address.

# Using validators

You specify your form fields in the [Form JSON File](https://github.com/tommikarkkainen/smoothforms/wiki/Form-JSON-files). You add a validator to a form field by adding one or more _validator commands_ into the `validators` parameter of the form field.

Some validator commands require arguments. An argument is passed by adding a colon (`:`) after the validator name, and adding the argument value after that.

## Validators available in smoothforms

### Validators for text strings

| Validator command | Arguments | Explanation                                                             | Available from version |
|-------------------|-----------|-------------------------------------------------------------------------|------------------------|
| `required`        | none      | Valid if user has entered anything besides an empty value               | 1.0                    |
| `email`           | none     | Valid if the value is a valid<sup>[1](#emailfootnote)</sup> email address | 1.0                   |
| `maxlen:<number>` | `<number>`: number  | Valid if the string is at most `<number>` characters long     | 1.0                    |
| `minlen:<number>` | `<number>`: number  | Valid if the string is at least `<number>` characters long    | 1.0                    |
| `pattern:<regex>` | `<regex>`: a regex pattern  | Valid if the string matches `<regex>`                 | 1.0                    |

### Numerical validators

| Validator command | Arguments | Explanation                                                             | Available from version |
|-------------------|-----------|-------------------------------------------------------------------------|------------------------|
| `numeric`         | none      | Valid if the form field value can be interpreted as a number            | 1.0                    |
| `integer`         | none      | Valid if the form field value can be interpreted as an integer number   | 1.0                    |
| `min:<minvalue>`  | `<minvalue>`: number  |  Valid if the value is at least `<minvalue>`                | 1.0                    |
| `max:<maxvalue>`  | `<maxvalue>`: number  |  Valid if the value is at most `<maxvalue>`                 | 1.0                    |

# Examples

A simple contact form might contain the following fields with the following validators. In this example, the form fields that ask for the person's name, email and the message they want to send have the `required` validator. This means smoothforms will not allow sending the form without something being entered in these fields.

The email field also contains the `email` validator to ensure that the user has to enter a valid email address. The message field specifies a minimum length for the text input, not allowing the user to send messages shorter than 20 characters.

The social media link field is voluntary for the user to fill, but if they do, it must match the regular expression pattern<sup>[2](#regexfootnote)</sup>. This pattern allows the user to only enter web addresses of the form `http://hugesocialmediawebsite.example/username` or `https://hugesocialmediawebsite.example/username`.

```json
  "fields": [
    {
      "name": "name",
      "label": "Your Name",
      "type": "input",
      "value": "",
      "validators": "required"
    },
    {
      "name": "email",
      "label": "Your Email",
      "type": "email",
      "validators": ["email", "required"]
    },
    {
      "name": "social",
      "label": "Do you have an account at a huge social media web site?",
      "type": "input",
      "validators": "pattern:/^http[s]?:\\/\\/hugesocialmediawebsite\\.example\\/[^\\/^\\s]+$/"
    },
    {
      "name": "message",
      "label": "Your Message",
      "type": "textarea",
      "validators": ["required","minlen:20"]
    },
    {
      "name": "accept_terms_conditions",
      "label": "I accept the terms and conditions of this form",
      "type": "checkbox",
      "validators": "required"
    },
    {
      "name": "submit",
      "value": "Send",
      "label": "send",
      "type": "submit"
    }
  ]
```
# Footnotes

<a name="emailfootnote">1</a>: The `email` validator is capable of accepting _most_ valid email addresses. It has been implemented using the FILTER_VALDIATE_EMAIL filter built into PHP, and as such it has the same limitations as the PHP filter. In particular, it will reject some relativey unusual email addresses, such as:
* addresses with non-latin (e.g. cyrillic) characters
* local addresses, such as `username@server`
* addresses with a dot right before the @ sign
* addresses with special characters enclosed in quotation marks, such as `"actually a v@lid email address!"@server.example`

Beware and test properly if you expect your users to have addresses that might cause problems.

<a name="regexfootnote">2</a>: Note that in the JSON file, backslashes belonging in the pattern must be escaped by entering `\\` instead of `\`.