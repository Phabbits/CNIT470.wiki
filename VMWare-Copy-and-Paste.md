Install the VMWare Remote Console from `\\rtfm.cit.lcl`.

With the VM powered off, edit the VM settings by _Right click VM | Edit Settings | VM Options | Advanced | Edit Configuration | **Add Configuration Params**_

Add the following:
* isolation.tools.paste.disable FALSE
* isolation.tools.copy.disable FALSE
* isolation.tools.SetGUIOptions.enable TRUE