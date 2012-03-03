# Hints preferences page

"Hints" are comments automatically added to the editor after "closing brackets" (mainly "}") to state which statement they are closing.  
The hints are **not** stored in the file, and cannot be edited (they are automatically updated when the statement changes).

<table style="text-align: left; width: 100%;" border="0" cellpadding="2" cellspacing="2">
  <tbody>
    <tr>
      <td style="vertical-align: top; width: 50%;">Some nested statements screen shot:<br>
      <img style="width: 512px; height: 384px;" alt="Some nested statements screen shot" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/all.JPG"><br>
      </td>
      <td style="vertical-align: top;">"if-else" screen shot:<br>
      <img style="width: 401px; height: 324px;" alt="if-else screen shot" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/if.JPG"><br>
      </td>
    </tr>
    <tr>
      <td style="vertical-align: top;">Preprocessor (C/C++ only) screen shot:<br>
      <img style="width: 356px; height: 304px;" alt="Preprocessot (C/C++ only) screen shot" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/preprocessor.JPG"><br>
      </td>
      <td style="vertical-align: top;"><br>
      </td>
    </tr>
  </tbody>
</table>

In this page you can set the preferences for enabling hints, when to show each statement type, the font attributes for each statement type and the display attributes for each statement type.

Notice that the configurations are per editor type (Java, C/C++, etc...) according to the tab selected.

<a name="EnableHints"></a>The "**Display hint in editor**" checkbox can be used to enable/disable showing hint. You can do this also using the toolbar button <img style="border: 1px solid ; width: 16px; height: 15px;" alt="" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/icons/hint.gif" hspace="0" vspace="0"> or by pressing Ctrl+[, Ctrl+H (the "Enable hints in editor" command).

The "**Always show hint when hovering**" checkbox can be used to disable/enable showing a hint when hovering over a "}". If enabled, the hint would be shown even if the hint's "Display hints in editor" is disabled or if there are less than "Min lines between brackets" lines between the opening and closing brackets.

"**Max length when hovered**" - When hovering over a "}", the hint's length would be this value (overriding the the hint's "Max length" parameter). This setting is applicable only if "Always show hint when hovering" is enabled.

## Using this preferences page
First select the "statement type" on the left and then configure it on the right.

The "- Default -" statement type is used to set the configuration used if the "Use default" checkbox is checked in one of the other "statement types".

Each editor has it's own supported statements (only C/C++ has "preprocessor" and only Java has "synchronized") so the different statement types would not be listed here, but they should be self-explanatory.

## When to show
"**Display hints in editor**" - Disable/enable this statement hints.  
"**Min lines between brackets**" - The minimal lines between the statement and it's closing bracket that would cause the hint to be shown (setting this to a low number, such as 1, would cause a hint to be shown for every closing bracket, which might show a lot of unnecessary information).

## Font
"**Foreground color**", "**Background color** - The colors of the hint.  
"**Italic**" - Should the hint font be "italic".

## Display
"**Max length**" - The maximal length of the hint. If the hint exceeds the maximal length, it would be shortened using the selected ellipsis function.  
"**Strip whitespaces**" - Strip whitespaces from the original statement when shown in the hint.  
(Ellipsis) "**In the middle**" - Put "..." in the middle of the hint to shorten it.  
(Ellipsis) "**At the end**" - Put "..." at the end of the hint to shorten it.

## Screen shot

This is how the preferences page looks like:  
<img style="width: 645px; height: 627px;" alt="This is how the preferences page looks like" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/hintsPref.JPG"><br>
