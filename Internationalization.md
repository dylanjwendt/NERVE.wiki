NERVE provides basic localization functions that you can use to add support for multiple languages to your game. This tutorial will show you how to do so.

## 1) Write your translations

By default, NERVE will look on the path `/res/lang` on the same server, though you can override this if you want. Wherever you store your translations, create a `.txt` file for each language. We recommend that you name these files using an ISO language code, an underscore, and an ISO country code; for example, "en_US", "en_GB", "fr_FR", or "de_DE". While this is our recommendation, you can use whatever name you want, such as "english", "french", "german".

A translation file is a list of keys and their translations, separated by '=' signs. Everything to the left of the first '=' is considered part of the key and everything to the right is considered part of the translation. For example:
```text
tutorial.hello=Hello
tutorial.substitions=Hello %1! %2
```

## 2) Get a localizer function

NERVE provides two kinds of localization functions: a traditional function, and a tagged template literal.

NERVE fetches translations from `${path}/${locale}.txt`. So if you used the default 'res/lang' path and named your English translations file "en_US.txt", you can get an English localizer like this:
```javascript
let tl = await getTemplateLocalizer("en_US");
let localize = await getLocalizer("en_US");
```

Its up to you which kind of function to use. We recommend you use a template localizer for translations that don't have substitutions, since its shorter, and a traditional function for ones that do have substitutions.

## 3) Translate text

Now that you have these localizer functions, you can start translating text.

```javascript
console.log(tl`tutorial.hello`)
// Prints: "Hello"

console.log(localize("tutorial.hello"))
// Prints: "Hello"
```

Translations can also have substitutions/parameters. If your translation has a '%' followed by a digit 0-9 anywhere, NERVE can substitute it with strings you pass in to the localization function.
```javascript
// For a template localizer, substitutions are passed in as tags
const p1 = "World";
const p2 = "How are you?"
console.log(tl`tutorial.substitutions ${p1} ${p2}`)

// For a function localizer, substitutions are passed as additional arguments
console.log(localize("tutorial.substitions", "World", "How are you?"))

// Both will print "Hello World! How are you?" to console
```

Some extra notes:
- NERVE substitutes left to right and does not actually look at the number. So whether your translation is "%3 %2 %1" or "%0 %0 %0", it will still get filled out left to right.
- NERVE does not check your substitutions; it's up to you to ensure that there are exactly enough substitutions to fill out the translation.
- If you want a percentage in your translation but not a substitution, you can escape it with a backslash; for example, "\%100 power".



