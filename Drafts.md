## Resource Collections
### Defining a Collection:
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

  <Style name="myStyle"> 
    <Color property="background" red="255" green="0" blue="23" alpha="0.2">
    <Color property="textColor" red="255" green="0" blue="23" alpha="0.2">
  </Style>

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

  <Resources paltform="windows"> 
    <string name="notPointless">A bunch of resources only set for windows</string>
  </Resources> 

  <!-- combinations of conditions ---> 
  <Image name="foot" landcape-width=">400" platform="ios" src="./apple-foot.png" />

  <!-- conditional imports! -->  

  <Resources lang="en" src="./tests/english.xml"/>
  <Resources lang="de" src="./tests/german.xml"/>

<Resources>
```
Inline:
```xml
<Composite x:xmlns="...">
  <x:Resources>
  </x:Resources>
</Composite>

```
Named as `resources.xml` they will automatically be picked up and be implicitly be valid for the current directory and all directories below. Resource collections with different names will only be picked up if explicitly merged into a resources.xml.

### Referencing a resource

`<TextView text="{hello}"/>`
This is probably better reserved for databinding.

`<TextView text="{{hello}}"/>`
Good? May also be a shorthand for certain databinding scenarios.

`<TextView text="{Resource hello}"/>`
The XAML way to do it. May be as a long form?

`<TextView text="{string hello}"/>`

This could be confused with the definition of a string instead of a reference to one. But less ambiguous for union types!

`<TextView x:style="{Style myStyle}"/>`

### Implementation

The output could look roughly like this:

```ts
import baseResource from '../resources.xml'; // or whatever the next higher resources.xml is

const resources = Object.assign({}, baseResources, { // better use prototypes (more flexible)
  // all unconditional resources, including implicit merges. Duplicates have to be sorted out before rendering.
  Font_default: '23px Arial',
  Color_default: '#0000ee',
  Image_icon: {src: "./icon.png", width: 500, height: 500},
  string_hello: 'Hello World!',
  number_twentyThree: 23,
  boolean_notFalse: true,
  string_outerText: 'merges during code generation so at max one resource file per directory exists'
});

if (device.platform === 'android') {
  // all assignments for android. 
}

if (device.platform === 'windows') {
  // all assignments for windows. 
}

if (device.platform === 'windows' && device.lang == 'de') {
  // all assignments for this particular set of conditions
}

export default resources;

```

UI:
```ts
import * as resources from './resources.xml.ts'; //or whatever the nearest resources.xml is

//...

new TextView{
  text: resources.string_default
});

```

Inline:
```ts
import * as tabris from 'tabris';
import baseResource from '../resources.xml';

const resources = {...};

export default class extends Composite {
 ...
}

export resources;

```
