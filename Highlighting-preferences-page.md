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

*Background color styles*  
"**None**" - Draw transparent background (in other words, ignore the background color selected, and don't draw a background)  
"**Solid**" - Draw a rectangle around the character and fill it with the background color (A, solid, black background looks like this: <img style="width: 11px; height: 19px;" alt="solid style example" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/solidStyleExample.JPG">).  
"**Outline**" - Draw a rectangle around the character, color its outline is the background color. Only the outline is drawn, the inside of the rectangle is transparent (An, outlined, black background looks like this: <img style="width: 11px; height: 21px;" alt="Outline style example" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/outlineStyleExample.JPG">).

*Annotation*  
"**Enable annotation**" - This option is applicable only for "Missing pair", if enabled, in addition to highlighting of the bracket whose missing a pair, an annotation would appear in the "overview ruler" and "vertical ruler". The annotation preferences (such as color, etc..) is configured in the "Annotations preferences page" (Preferences: General-&gt;Editors-&gt;Text Editors-&gt;Annotations) under the "Bracket missing pair" annotation type.

<a name="SurroundingBrackets"></a>
## Surrounding brackets
This section is dedicated for bracket pairs surrounding the cursor. 

The "Enable" checkbox can be used to enable/disable highlighting of surrounding brackets. You can do this also using the toolbar button <img style="width: 18px; height: 14px;" alt="" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/icons/surrounding.gif"> or by pressing Ctrl+B, Ctrl+S (the "Enable surrounding brackets" command).

You can choose which bracket pairs would highlighted ("{" , "[", etc..) and how many.
You can also ignore pairs whose brackets are close to each other.

<a name="MouseHover"></a>
## Mouse hover

"**Show matching pairs of the brackets near the hover point**" - If enabled, when you hover near a bracket, the bracket pair will be highlighted automatically (up to 4 pairs can be highlighted at once). You can also enable/disable this option using the toolbar button <img style="width: 18px; height: 16px;" alt="" src="../icons/hoveredBrackets.gif"> or by using a key binding you define for the "Enable hovered brackets" command.

"**Show popup with the pair of the hovered bracket (if not visible)**" - If enabled, when hovering over a "}" (a closing curly bracket) whose matching opening bracket (i.e. "{") is outside the visible screen boundaries, a popup window will appear, above the editor, with 3 lines surrounding the opening bracket (one line before and one line after).

"**Unless there is a hint on the closing bracket**" - If enabled, a popup, as described in the paragraph above, will not appear if the closing bracket has a "hint". This option is applicable only if "Show popup with the pair of the hovered bracket (if not visible)" is enabled. 


## Screen shot

This is how the preferences page looks like:

<img style="width: 646px; height: 630px;" alt="This is how the preferences page looks like" src="https://github.com/chookapp/Bracketeer/raw/master/Bracketeer/doc/BracketHighlightingPref.JPG">
