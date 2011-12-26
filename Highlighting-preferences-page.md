# Highlighting preferences page

In this page you can set the preferences of: <a href="#BracketsHighlighting">brackets highlighting
colors</a>, <a href="#SurroundingBrackets">which cursor surrounding brackets are shown</a> and <a href="#MouseHover">whether to show the matching bracket on hover</a>.

Notice that the configurations are per editor type (Java, C/C++, etc...) according to the tab selected.


<table style="text-align: left; width: 100%;" border="0" cellpadding="2" cellspacing="2">

  <tbody>
    <tr>
      <td style="vertical-align: top; width: 50%;">Brackets surrounding the cursor screen shot:<br>
      <img style="width: 520px; height: 67px;" alt="Brackets surrounding the cursor screen shot" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/surrounding.JPG"><br>
      </td>
      <td style="vertical-align: top;">Missing brackets screen shot:<br>

      <img style="width: 325px; height: 145px;" alt="Missing brackets screen shot" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/missing.JPG"></td>
    </tr>
  </tbody>
</table>


<a name="BracketsHighlighting"></a>
## Brackets highlighting

In this section you can choose the foreground and background colors for matching brackets and for brackets without a match.

Select on of the "highlighting types", on the left, and then the colors, on the right.

"**- Default -**" - This would be the configuration used if the "Use default" checkbox is checked in one of the other "highlighting types".  
"**Pair 1 (closest)**", "**Pair 2**", "**Pair 3**", "**Pair 4 (farest)**" - The colors of the 4 closest bracket pairs surrounding the cursor (or hovered with the mouse). "Pair 1" is the 1st pair surrounding the cursor and "Pair 4" is the 4th pair.  
"**Missing pair**" - This is the color of brackets which have no pair. All such brackets in the document would be highlighted.

<a name="SurroundingBrackets"></a>
## Surrounding brackets
This section is dedicated for bracket pairs surrounding the cursor. 

The "Enable" checkbox can be used to enable/disable highlighting of surrounding brackets. You can do this also using the toolbar button <img style="width: 18px; height: 14px;" alt="" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/icons/surrounding.gif"> or by pressing Ctrl+B, Ctrl+S (the "Enable surrounding brackets" command).

You can choose which bracket pairs would highlighted ("{" , "[", etc..) and how many.

<a name="MouseHover"></a>
## Mouse hover
When you hover over a bracket, the bracket pair can be highlighted automatically.

You can enable/disable this option using the "Enable" checkbox. You can do this also using the toolbar button <img style="width: 18px; height: 16px;" alt="" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/icons/hoveredBrackets.gif"> or by using a key binding you define for the "Enable hovered brackets" command.

## Screen shot

This is how the preferences page looks like:

<img style="width: 393px; height: 508px;" alt="This is how the preferences page looks like" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/BracketHighlightingPref.JPG">
