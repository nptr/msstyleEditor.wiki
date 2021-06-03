There are two different locations for the window frames and other components. The `Window` class and the `DWMWindow` class.
The first represents the lightweight "Basic" design that is used when you disable Windows Aero, window transparency or you see for a few seconds when the DWM crashes. You typically don't need to bother modding it. The second one is the one is the default and you see it daily. I'll thus only show the `DWMWindow` class.

### The Obvious

The first part is rather self explanatory. In the image below you see the most important parts marked. Not shown is for example is the rare HELPBUTTON but that is handled analog to the MIN/MAX/RESTORE buttons. Also not shown are the [?]BUTTONGLOW items which are just the mouse over effects.

<table>
<tr>
<th>Class Name / Location</th>
<th>Window Inactive & Active</th>
</tr>
<tr>
<td>

1. DWMWindow > FRAME[L/T/R/B]
2. DWMWindow > MINBUTTON_GLYPH_[DPI]
3. DWMWindow > MAXBUTTON_GLYPH_[DPI]
4. DWMWindow > CLOSEBUTTON_GLYPH_[DPI]
5. DWMWindow > MINBUTTON[INACTIVE]
6. DWMWindow > RESTOREBUTTON[INACTIVE]
7. DWMWindow > CLOSEBUTTON[INACTIVE]
8. DWMWindow > TOOLFRAME[L/T/R/B]
9. DWMWindow > [TOOL]FRAME[L/T/R/B]SHADOW

</td>
<td>

![Windows](https://user-images.githubusercontent.com/5485569/120704354-c6015480-c4b6-11eb-9613-7ad37805dd96.png)

</td>
</tr>
</table>

### The Advanced
TODO