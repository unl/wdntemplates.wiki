Element styles are applied directly to an [element](https://github.com/unl/wdntemplates/wiki/HTML-Elements), but other styles can be applied by adding classes to the elements in the markup. Most classes are prefixed with the `dcf-` namespace to avoid code collisions with third-party or custom styles. Styles specific to the University of Nebraska–Lincoln theme are instead prefixed with the `unl-` namespace. Please prefix your own custom styles with a namespace unique to your organization.

# UNL-Specific Classes

## Background Blend Modes
Utility classes to apply `background-blend-mode` to elements.

| Class                | Description                         |
|----------------------|-------------------------------------|
| `.unl-bg-multiply`   | `background-blend-mode: multiply`   |
| `.unl-bg-soft-light` | `background-blend-mode: soft-light` |

## Background Colors
Utility classes for background colors use the `bg` notation.

### Primary Brand Background Colors
| Class                | Hex Color | Description        |
|----------------------|-----------|--------------------|
| `.unl-bg-scarlet`    | `#d00000` | scarlet            |
| `.unl-bg-cream`      | `#fefdfa` | cream              |
| `.unl-bg-cream@dark` | `#fefdfa` | cream in dark mode |

### Secondary Brand Background Colors
Use in infographics, charts and graphs. **Do not flood!**
| Class                       | Hex Color | Description                |
|-----------------------------|-----------|----------------------------|
| `.unl-bg-cerulean `         | `#42a7c6 ` | cerulean                  |
| `.unl-bg-green `            | `#00784e ` | green                     |
| `.unl-bg-light-green`       | `#e7f1ea ` | light green               |
| `.unl-bg-light-green@dark`  | `#e7f1ea ` | light green in dark mode  |
| `.unl-bg-blue`              | `#007197 ` | blue                      |
| `.unl-bg-light-blue`        | `#e7f0f0 ` | light blue in dark mode   |
| `.unl-bg-light-blue@dark`   | `#e7f0f0 ` | light blue in dark mode   |
| `.unl-bg-purple`            | `#b32d9c ` | purple                    |
| `.unl-bg-light-purple`      | `#f7eaf1 ` | light purple              |
| `.unl-bg-light-purple@dark` | `#f7eaf1 ` | light purple in dark mode |
| `.unl-bg-yellow `           | `#ffd74e ` | yellow                    |
| `.unl-bg-orange `           | `#f58a1f ` | orange                    |

### User Interface Background Colors
| Class                         | Hex Color | Description                 |
|-------------------------------|-----------|-----------------------------|
| `.unl-bg-lightest-gray `      | `#f6f6f5 ` | lightest gray              |
| `.unl-bg-lightest-gray@dark ` | `#f6f6f5 ` | lightest gray in dark mode |
| `.unl-bg-lighter-gray`        | `#ebebea ` | lighter gray               |
| `.unl-bg-lighter-gray@dark`   | `#ebebea ` | lighter gray in dark mode  |
| `.unl-bg-light-gray`          | `#e3e3e2 ` | light gray                 |
| `.unl-bg-light-gray@dark`     | `#e3e3e2 ` | light gray in dark mode    |
| `.unl-bg-dark-gray`           | `#6b6b68 ` | dark gray                  |
| `.unl-bg-darker-gray`         | `#424240 ` | darker gray                |
| `.unl-bg-darkest-gray`        | `#242423 ` | darkest gray               |

## Background Images
Utility classes for background images use the `bg` notation. Illustrated patterns can be combined with the `.unl-bg-soft-light` class which applies a soft light background blend mode to the image and allows for the pattern to be placed over any background color.

| Class                        | Description                                     |
|------------------------------|-------------------------------------------------|
| `.unl-bg-grit`               | grit background pattern                         |
| `.unl-bg-diagonal-gradients` | diagonal gradients background pattern           |
| `.unl-bg-campus`             | illustrated general campus background pattern   |
| `.unl-bg-landmarks`          | illustrated campus landmarks background pattern |
| `.unl-bg-majors`             | illustrated academic majors background pattern  |

## Border Colors

### Border Colors (All Sides)
Utility classes for border colors (all sides) use the `b` notation.

| Class                  | Hex Color | Description              |
|------------------------|-----------|--------------------------|
| `.unl-b-scarlet`       | `#d00000` | scarlet, all sides       |
| `.unl-b-cream`         | `#fefdfa` | cream, all sides         |
| `.unl-b-lightest-gray` | `#f6f6f5` | lightest gray, all sides |
| `.unl-b-lighter-gray`  | `#ebebea` | lighter gray, all sides  |
| `.unl-b-light-gray`    | `#e3e3e2` | light gray, all sides    |
| `.unl-b-gray`          | `#c7c8ca` | gray, all sides          |
| `.unl-b-dark-gray`     | `#6b6b68` | dark gray, all sides     |
| `.unl-b-darker-gray`   | `#424240` | darker gray, all sides   |
| `.unl-b-darkest-gray`  | `#242423` | darkest gray, all sides  |

### Border Top Colors
Utility classes for `border-top` colors use the `bt` notation.

| Class                   | Hex Color | Description        |
|-------------------------|-----------|--------------------|
| `.unl-bt-scarlet`       | `#d00000` | scarlet, top       |
| `.unl-bt-cream`         | `#fefdfa` | cream, top         |
| `.unl-bt-lightest-gray` | `#f6f6f5` | lightest gray, top |
| `.unl-bt-lighter-gray`  | `#ebebea` | lighter gray, top  |
| `.unl-bt-light-gray`    | `#e3e3e2` | light gray, top    |
| `.unl-bt-gray`          | `#c7c8ca` | gray, top          |
| `.unl-bt-dark-gray`     | `#6b6b68` | dark gray, top     |
| `.unl-bt-darker-gray`   | `#424240` | darker gray, top   |
| `.unl-bt-darkest-gray`  | `#242423` | darkest gray, top  |

### Border Right Colors
Utility classes for `border-right` colors use the `br` notation.

| Class                   | Hex Color | Description          |
|-------------------------|-----------|----------------------|
| `.unl-br-scarlet`       | `#d00000` | scarlet, right       |
| `.unl-br-cream`         | `#fefdfa` | cream, right         |
| `.unl-br-lightest-gray` | `#f6f6f5` | lightest gray, right |
| `.unl-br-lighter-gray`  | `#ebebea` | lighter gray, right  |
| `.unl-br-light-gray`    | `#e3e3e2` | light gray, right    |
| `.unl-br-gray`          | `#c7c8ca` | gray, right          |
| `.unl-br-dark-gray`     | `#6b6b68` | dark gray, right     |
| `.unl-br-darker-gray`   | `#424240` | darker gray, right   |
| `.unl-br-darkest-gray`  | `#242423` | darkest gray, right  |

### Border Bottom Colors
Utility classes for `border-bottom` colors use the `bb` notation.

| Class                   | Hex Color | Description           |
|-------------------------|-----------|-----------------------|
| `.unl-bb-scarlet`       | `#d00000` | scarlet, bottom       |
| `.unl-bb-cream`         | `#fefdfa` | cream, bottom         |
| `.unl-bb-lightest-gray` | `#f6f6f5` | lightest gray, bottom |
| `.unl-bb-lighter-gray`  | `#ebebea` | lighter gray, bottom  |
| `.unl-bb-light-gray`    | `#e3e3e2` | light gray, bottom    |
| `.unl-bb-gray`          | `#c7c8ca` | gray, bottom          |
| `.unl-bb-dark-gray`     | `#6b6b68` | dark gray, bottom     |
| `.unl-bb-darker-gray`   | `#424240` | darker gray, bottom   |
| `.unl-bb-darkest-gray`  | `#242423` | darkest gray, bottom  |

### Border Left Colors
Utility classes for `border-left` colors use the `bl` notation.

| Class                   | Hex Color | Description         |
|-------------------------|-----------|---------------------|
| `.unl-bl-scarlet`       | `#d00000` | scarlet, left       |
| `.unl-bl-cream`         | `#fefdfa` | cream, left         |
| `.unl-bl-lightest-gray` | `#f6f6f5` | lightest gray, left |
| `.unl-bl-lighter-gray`  | `#ebebea` | lighter gray, left  |
| `.unl-bl-light-gray`    | `#e3e3e2` | light gray, left    |
| `.unl-bl-gray`          | `#c7c8ca` | gray, left          |
| `.unl-bl-dark-gray`     | `#6b6b68` | dark gray, left     |
| `.unl-bl-darker-gray`   | `#424240` | darker gray, left   |
| `.unl-bl-darkest-gray`  | `#242423` | darkest gray, left  |

## Box Shadow
Add a `box-shadow` to an element with `.unl-box-shadow`

## Colors

### Primary Brand Colors
### Secondary Brand Colors
### User Interface Brand Colors
### Color Variables

## Fonts
| Class               | Description                |
|---------------------|----------------------------|
| `.unl-font-sans`    | sans-serif font: Work Sans |
| `.unl-font-serif`   | serif font: Source Serif ([requires additional JavaScript](https://github.com/unl/wdntemplates/wiki/JavaScript#extended-fonts)) |
| `.unl-font-display` | display font: Liberator      |
| `.unl-font-mono`    | monospace system fonts stack |

## Frames
Add frames to an element.
| Class               | Description                                           |
|---------------------|-------------------------------------------------------|
| `.unl-frame-circle` | Add a circular frame to an element                    |
| `.unl-frame-quad `  | Add a quadrilateral (rectangular) frame to an element |

## Heroes
### Legacy Hero
Code for legacy hero:
```html
<!-- InstanceBeginEditable name="hero" -->
<div class="dcf-hero dcf-d-flex dcf-relative unl-hero-legacy unl-bg-darkest-gray">
<!-- InstanceEndEditable -->
  <div class="dcf-hero-group-1">
    <div class="dcf-breadcrumbs-wrapper">
      <nav class="dcf-breadcrumbs" id="dcf-breadcrumbs" role="navigation" aria-label="breadcrumbs">
        <!-- InstanceBeginEditable name="breadcrumbs" -->
        <ol>
          <li><a href="https://arts.unl.edu/music">Glenn Korff School of Music</a></li>
          <li><a href="https://arts.unl.edu/music/beyond-classroom">Beyond the Classroom</a></li>
          <li><span aria-current="page">Ensembles</span></li>
        </ol>
        <!-- InstanceEndEditable -->
      </nav>
    </div>
    <header class="dcf-page-title" id="dcf-page-title">
      <!-- InstanceBeginEditable name="pagetitle" -->
      <p class="dcf-subhead unl-font-sans unl-cream">Overline lorem ipsum</p>
      <h1 class="dcf-uppercase unl-cream">Undergraduate Page title</h1>
      <p class="dcf-subhead dcf-mt-4 unl-font-sans unl-cream">Subhead lorem ipsum</p>
      <!-- InstanceEndEditable -->
    </header>
    <!-- InstanceBeginEditable name="herogroup1" -->
    <a class="dcf-mt-5 dcf-btn dcf-btn-inverse-primary" href="#">Button 1</a>
    <a class="dcf-mt-5 dcf-btn dcf-btn-inverse-secondary" href="#">Button 2</a>
    <!-- InstanceEndEditable -->
  </div>
  <!-- InstanceBeginEditable name="herogroup2" -->
  <div class="dcf-hero-group-2 dcf-w-100% dcf-overflow-hidden">
    <div class="dcf-h-100% dcf-w-100% dcf-relative">
      <img
        class="dcf-obj-fit-cover dcf-h-100% dcf-w-100% unl-legacy-hero-bg"
        sizes="100vw"
        srcset="wdn/templates_5.0/images/dev/150821-tunnel-325-sm-min.jpg 284w,
                wdn/templates_5.0/images/dev/150821-tunnel-325-md-min.jpg 505w,
                wdn/templates_5.0/images/dev/150821-tunnel-325-lg-min.jpg 898w,
                wdn/templates_5.0/images/dev/150821-tunnel-325-xl-min.jpg 1596w"
        src="data:image/gif;base64,R0lGODlhAQABAAAAADs="
        alt="New students flow onto the field of Memorial Stadium during the annual Tunnel Walk.">
      <small class="dcf-absolute dcf-pin-bottom dcf-pin-right dcf-pt-2 dcf-pr-4 dcf-pb-2 dcf-pl-4 dcf-txt-3xs unl-font-sans unl-cream unl-legacy-hero-caption">Photo by Craig Chandler</small>
    </div>
  </div>
  <!-- InstanceEndEditable -->
</div>
```

## Letter Spacing
| Class       | Description                                       |
|-------------|---------------------------------------------------|
| `.unl-ls-0` | `letter-spacing: 0`                               |
| `.unl-ls-1` | `letter-spacing: .01em`                           |
| `.unl-ls-2` | `letter-spacing: .06em`                           |
| `.unl-ls-3` | `letter-spacing: .1em`                            |
| `.unl-ls-h` | slightly tighter letter-spacing to match headings |

## Scroll Animations
| Class       | Description                                       |
|-------------|---------------------------------------------------|
| `.unl-scroll-fx-fade-in` | fade from `0` to `1` `opacity` when scrolled into viewport                               |
| `.unl-scroll-fx-move-left` | move from right to left when scrolled into viewport                           |
| `.unl-scroll-fx-move-right` | move from left to right when scrolled into viewport                           |
| `.unl-scroll-fx-move-up` | move up when scrolled into viewport                            |
| `.unl-scroll-fx-children-fade-in` | fade from `0` to `1` `opacity` all direct children when scrolled into viewport |

All of the above classes [require additional JavaScript](https://github.com/unl/wdntemplates/wiki/JavaScript#scroll-animations) to be included once on the page.

# Print
| Class               | Description               |
|---------------------|---------------------------|
| `.dcf-d-none@print` | display none when printed |
