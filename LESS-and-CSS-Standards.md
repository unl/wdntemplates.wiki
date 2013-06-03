## LESS Preprocessor
All custom developed styles should be done in LESS. CSS is generated through an automated build process.

## Methodology
For style organization, we're attempting to adhere to the [SMACSS methodology] (https://smacss.com/book/).

### File Organization
The following directories are in the /wdn/templates_4.0/LESS directory.

#### _mixins
Variables and functions which do not directly output CSS only.

#### base
HTML reset (normalize.less) and non-specific typography.

#### layouts
Herein lies the majority of styles. 