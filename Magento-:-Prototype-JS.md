* Two Selectors

There are two kinds of document element selector in Prototype JS : $() and $$(). The selector $() is the wrapper function of document.getElementById() method so the parameter for this selector is the value of element's ID.This is not a css selector.On the contrary, the selector $$() method is css selector which is on the basis of selector engine.

* Selector Engine

In Prototype, $$() defines the select method, but it is the proxy method of selector engine. The selector engine Sizzle is adapted into Prototype library. When you call the select method, it goes into Sizzle's select method finally. 