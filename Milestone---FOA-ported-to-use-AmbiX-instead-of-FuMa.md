# Content

* [Naming conventions](#naming-conventions)
* [Code refactoring](#code-refactoring)
* [GUI Improvements](#gui-improvements)
    * [State that plugin uses AmbiX](#state-that-plugin-uses-ambix)
    * [Warning when an insufficient number of channels](#warning-when-an-insufficient-number-of-channels)
    * [Redraw efficiency](#redraw-efficiency)
    * [Different background colours for encoders, transforms and decoders](#different-background-colours-for-encoders-transforms-and-decoders)
    * [Improve GUI for encoders](#improve-gui-for-encoders)
    * [Update GUIs for FOA Transforms](#update-guis-for-foa-transforms)
    * [Add loudspeaker polarity indicator to decoder GUIs](#add-loudspeaker-polarity-indicator-to-decoder-guis)
    * [Review mouse action in small interfaces](#review-mouse-action-in-small-interfaces)
    * [Report latency in kernel-based plugins](#report-latency-in-kernel-based-plugins)

&nbsp;

&nbsp;




# Naming conventions

As plugins are updated, their names need to change so that old and new versions are not mixed up in Reaper projects. The approach to this will be similar to how Blue Ripple did the same transition:

* Old version has names starting with `ATK FOA (something)`
* New version has names starting with `ATK O1A (something)`

&nbsp;

&nbsp;




# Code refactoring

Make all atk library code use namespace pseudo-objects as outlined [here](http://reaper.fm/sdk/js/userfunc.php#js_userfunc), similar to how this is done in the [cookdsp](https://github.com/belangeo/cookdsp) library

&nbsp;

&nbsp;




# GUI Improvements

## State that plugin uses AmbiX

For plugins with GUIs this can be part of the GUI.

For plugins without GUIs I need to consider how best to do this. Maybe all plugins should have GUIs, even if they are not really used for anything? Combined with the below point, there are strong arguments for always providing GUIs.

Is this to behave differently when the GUI window is large or small (small as when embedded in Track or Mixer Panels?)

&nbsp;
