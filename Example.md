Please see code of <a href="https://github.com/Mirkes/JavaEPSGraphics/wiki/EPSDemo">EPSDemo</a> for example.

You can see PNG output of EPSDemo in the first figure below and EPS output converted to png in the second one.

<img width="250" src="https://github.com/Mirkes/JavaEPSGraphics/blob/master/Figures/PngFig.png"/>
<img width="250" src="https://github.com/Mirkes/JavaEPSGraphics/blob/master/Figures/PngFromEPS.PNG"/>

Four EPS files were formed for this figure:

 3,115 bytes <a href="https://github.com/Mirkes/JavaEPSGraphics/blob/master/Figures/DebOffFontOff.eps">DebOffFontOff.eps</a> without debug and fonts

15,407 bytes <a href="https://github.com/Mirkes/JavaEPSGraphics/blob/master/Figures/Deb off font on.eps">Deb off font on.eps</a> without debug but with fonts

16,073 bytes <a href="https://github.com/Mirkes/JavaEPSGraphics/blob/master/Figures/Deb on font off.eps">Deb on font off.eps</a> with debug but without fonts

28,436 bytes <a href="https://github.com/Mirkes/JavaEPSGraphics/blob/master/Figures/Deb on font on.eps">Deb on font on.eps</a> with debug and fonts

Information of debugger contains number of active MyEPSGraphics and operation which was done. For detailed meaning of each record see text of MyEPSGraphics.java.
File with debug information can be used as usual eps file because all debug information is stored in commentaries.