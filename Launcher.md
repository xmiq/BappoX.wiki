### Intention for the project

The launcher project is intended to be a simple way to get the program running.

### For Developers

This project contains only the program.cs for the application.

**Program.cs**

It uses the common project in order to use reflection to get an instance of the form, and to get the path of the string from the settings file using the keyword `Loader`.

### Troubleshooting

IO Error:

The following files are required in the root of the directory (same as the program):
* [settings.ini](https://github.com/xmiq/BappoX/blob/master/BappoX/PluginManager/settings.ini) (location of the plugins)
* interfaces.dll (ties all the components together)

If both of the files are there, ensure that settings.ini is [formatted correctly](https://github.com/xmiq/BappoX/wiki/The-Settings-File) and all of them components in it actually exist.
