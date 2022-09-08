# Blank documentation window on R2020b
The problem is with the font used by **Matlab** to display the documentation.

This is what worked for me:
* In the **`Home`** menu select **`Preferences`**
* Select **`Fonts`**
* In **`Desktop code font`** select
  * _`SansSerif`_, _`Plain`_, _`10`_
* In **`Desktop text font`**
  * Untick **`Use system font`**
  * Choose _`Serif`_, _`Plain`_, _`10`_
  * Press **`Apply`** then **`OK`**

NOTES:
* I don't know how to fix this non-manually [Enrico: it may just require to change those entries inside a file in `~/.matlab/R2020b/`,
  like `MatlabDesktop.xml`, or `matlab.prf`, or `matlab.settings`, or ... There are so many and I havn't investigated]
* In **R2022a** this works by default
