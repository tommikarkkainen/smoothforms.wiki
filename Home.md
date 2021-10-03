Welcome to the smoothforms wiki!

# Getting started with smoothforms

To quickly try out smoothforms, simply upload the smoothforms directory on your server in a directory that is public to the Internet. Assuming you uploaded the directory as something like `~/public_html/smoothforms`, you can then do this:

```
% cd ~/public_html/smoothforms
% cd forms
% cp contact.example contact.json
```
This copies one of the example forms into a JSON file that can be used by smoothforms to display and handle the form defined in the JSON file. Now, open the file in a text editor, e.g. nano: `nano -w contact.json` and find the line where the `sendto` variable is set. Change the placeholder address into yours and save the file.

You should now be able<sup>1)</sup> to open `http://yourwebsite.example/smoothforms/contact` and see the contact form defined in `forms.contact.json`. You should also be able to fill in the form and send it to your email address!

Feel free to take a closer look at the JSON file to see how it works and fiddle around with it. Maybe it suits your needs almost as it is. Or maybe you'd like to take a look at all the capabilities offered by the [JSON files](https://github.com/tommikarkkainen/smoothforms/wiki/Form-JSON-files).

<sup>1)</sup> URL rewriting works, at this point, only when using an Apache web server with mod_rewrite enabled. If you're running a different server setup, you can access the form via `http://yourwebsite.example/smoothforms/?form=contact`, and it will work just as well! A pull request that implements URL rewriting for other web servers would be greatly appreciated!


# On the internals of smoothforms

## Directory structure

The main directory of the project contains the main script of the project. User files go in the `forms/` directory (JSON files that describe forms) and `templates` directory (HTML files for creating form templates). There should be no need to edit any files in the other directories in when deployed to actual use.

## Repository branches

The `main` branch of the smoothforms code repository is the main development branch. New code is merged into it from feature branches that have originally branched off of `main`.

The `release` branch is a stable branch that is fit for use in production. 