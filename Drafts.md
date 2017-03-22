## Resource Collections

```xml
<Resources xmlns="....">

  <Font name="default">23px Arial</Font>
  <Color name="default">#0000ee</Color> <!-- no clash... type is part of the key -->
  <Image name="icon">{src: "./icon.png", width: 500, height: 500}</Image>
  <string name="hello">Hello World!</string>
  <number name="twentyThree">23</number>
  <boolean name="notFalse">true</boolean>

  <Font name="other" size="23px" family="Arial" style="italic"/>
  <Color name="red" red="255" green="0" blue="23" alpha="0.2">
  <Image name="icon2" src="./icon2.png" width="500" height="500"/>
  <string name="hello">Hello World!</string>
  <number name="twentyFour" value="24"/>
  <boolean name="notTrue" value="false">

  <!-- Merging resources -->

  <Resources> 
    <string name="pointless">This is not very useful yet</string>
  </Resources> 

  <Resources src="./texts.xml"/> 
  <Resources src="..resources.xml"/> <!-- already done implicitly! -->

  <!-- conditional resources -->

  <Font name="default" platform="android">35px</Font> <!-- overrides the previous default font on android-->
  <Image name="hand" dip="1px" src="./hand.png" />
  <Image name="hand" dip=">1px" src="./big-hand.png" />
  <string name="home" lang="de">Zuhause</string>

  <!-- combinations of conditions ---> 
  <Image name="foot" landcape-width=">400" platform="ios" src="./apple-foot.png" />

  <!-- conditional imports! -->  

  <Resources lang="en" src="./tests/english.xml"/>
  <Resources lang="de" src="./tests/german.xml"/>

<Resources>
```