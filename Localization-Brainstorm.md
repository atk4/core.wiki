**DRAFT**

As we are working on localization implementation for ATK frameworks, we are looking for the best possible way which we can use in our libraries, add-on authors could use and that users would be comfortable using.

Traditional approach is to have array of translation strings (as php file) or non-php. I'll start by explaining why those are not good.

## Non PHP-files

Non-php files such as `.po` exist in other applications. Unfortunately to locate the file like that from inside a library, something like this is needed:

``` php
$filename = __DIR__.'/../lang/file.po';
```

This is inconvenient and require certain structure also making it hard to override files.

## What about includes with PHP arrays

Sample of the file would be this:

``` php
<?php
$translations = [
  'hello'=>'привет',
];
```

Similarly to the files above, one must require to include the file using additional filesystem logic, so they must reside in a specific place on the filesystem.

## Anything else other than a class

Would other require manual installation of the asset during "composer" run (introducing extra moving pieces and complexity) or would require on some trickery at the moment when files are loaded.

## PHP Classes

Benefit of class is that we do not need to locate it or load it. We can simply use:

``` php
$translation = LocalizeClass::strings['What is this?'];
```

Several formats were considered (so that we can recommend them to lokalise.com):

``` php
namespace atk4\data;
class Translation {
  const strings = [
    'What is this?'=> 'Что это?',
    'Foo'=> 'Фу',
  ]
}
```

However there is no way to extend existing class by extending strings. Also if it's not global, then we might need to instantiate object every time translation is needed (since we won't necessarily want to keep track of all the strings)

## Translation distribution

We have agreed that all our libraries should contain translation strings for several languages and we will integrate with www.lokalise.com through Github integration - making it easy for anyone else to submit new translations. (although currently there may be some enrolment process - adding person to the team manually).

## Invocation

Traditionally translation is done like this:

``` php
$translated = _('What is this?');
```

There are two problems here.

### Arguments

Sometimes we want to pass argument, e.g. "file %s does not exist". We considering using sprintf and also using a simple named arguments "file {file} does not exist". 

We agreed that we will use a format compatible to some more powerful translation libraries, but would implement a simple version that would work out-of-the-box. (More complex versions support advanced logic in translation strings for more complex language features).

### Namespace

We do not want clashes between strings from different add-ons and also wish that developers could use the same mechanism to do their own strings.

Not keeping lists of translations in a central place puts limitations on manipulating them. We can't patch them up inside the App either. 

### Final invocation 

After much debate, the final invocation would be like this:

``` php
namespace any\namespace;
class AnyClass {
  use \atk4\core\TranslationTrait;  // defines _() method

  function anyfunction() {
    echo $this->_('What is this?', __NAMESPACE__);
  }
}
```

This will be resolved to a class "__NAMESPACE__".\Locale\En". This also makes it possible to add extra strings when extending the class:

``` php
namespace my;
class Custom extends any\namespace\AnyClass {
  function otherfunction() {
    echo $this->_('What is that?');
  }
}
```

In this case global namespace is used for location (unless specified) and this does not affect strings already declared in the file. It's not possible to change those strings, however. 