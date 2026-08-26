# Layout charter

> [!NOTE]
> This charter is specific to the **RERO ILS** interfaces.

Interface conventions for the RERO ILS applications.

## Which framework where

There is no single one, and the charter predates the current split. What a project *ships* is not the whole story either — a public Jinja page ends up with Bootstrap, Tailwind and PrimeNG all at once, because it embeds an Angular bundle.

| Project | Ships |
| --- | --- |
| `rero-ils`, the **Jinja** templates | **Bootstrap 4.5** + jQuery + FontAwesome, bundled by webpack from `rero_ils/theme/assets/scss/` (`theme/webpack.py`) |
| `rero-ils-ui` → **admin**, the professional interface | **PrimeNG 21** + **Tailwind 4**, no Bootstrap |
| `rero-ils-ui` → **public-search** | PrimeNG + Tailwind, **plus** Bootstrap — it gets its own `bootstrap_styles.scss` entry in `angular.json`, because it is embedded in the Bootstrap-based Jinja pages |
| `ng-core`, `sonar-ui` | PrimeNG 21 + Tailwind 4, no Bootstrap |

### What a public page actually loads

`rero_ils/theme/templates/rero_ils/page.html` declares the cascade order explicitly, then pulls in the Angular bundle before its own:

```html
<style>
  @layer bootstrap, babel, theme, base, rero-ils-ui, primeng, utilities;
</style>
{{ angular_assets('@rero/rero-ils-ui/dist/public-search/browser', 'css') }}
{{ webpack['global.css'] }}
```

So **Tailwind and PrimeNG do reach the backend pages** — not from the backend's own bundle, which knows nothing about them, but through the `public-search` bundle it embeds. Tailwind lands in the `base`, `theme` and `utilities` layers; Bootstrap and the theme SCSS in `bootstrap`, the lowest.

Tailwind is **prefixed**: the utilities are imported with `prefix(ui)`, so the classes are written `ui:flex`, `ui:mt-5`, `ui:text-xl` — an unprefixed `flex` is not a Tailwind class here.

> [!IMPORTANT]
> **The button section below is written for Bootstrap** (`btn btn-primary`, `btn-outline-danger`, …). Those class names apply to the Jinja templates and to `public-search`; in the **admin** interface, use the PrimeNG components and map the *intent* — outline by default, one primary action per page, red for destructive — rather than the class names.

The declared layer order is also what makes the [per-organisation stylesheets](organisation-customization.md) work the way they do.

Sections left aside for now — administration bar, navigation areas, input and search fields, drop-down menus, colour scheme, error handling, wait time management — are not documented yet.

## Information architecture

### Header and menus

The main navigation is a horizontal bar made of several menus, which open on click. On small screens, the bar collapses into a hamburger menu.

### Multiple windows

Multiple windows are handled by the browser tabs; the application does not open windows of its own.

## Navigation and interaction

### Links

Internal to RERO ILS:

* all internal links open in the current window;
* when following a link would lose the current transaction, a modal asks for confirmation.

External to RERO ILS:

* all links to another application — RERO or not — open in a new tab and are marked with a small icon, as Wikipedia does.

### Buttons

1. Use outline buttons by default.
1. Unless a specific action is to be encouraged (call to action): that one is a primary button. **Only one per page**, and it is not mandatory.
1. All destructive actions are red (danger).
1. When there is enough room, use a label. An icon in addition is optional.
   > [!WARNING]
   > Within one group of buttons, do not mix buttons with and without an icon.

   ![Buttons with labels](correct-button-outline.png)
1. When room is scarce, use an icon-only button — and [make it accessible](https://developer.mozilla.org/docs/Web/HTML/Element/button#accessibility).

   ![Icon-only buttons](correct-button-icons.png)

<table>
    <tr>
        <th></th>
        <th>Primary action<br/>enabled/disabled</th>
        <th>Secondary action<br/>enabled/disabled</th>
    </tr>
    <tr>
        <td></td>
        <td>Usage: the main action, only one per page if possible. Ex: save, request, delete (in the delete confirmation popup)</td>
        <td>Usage: standard actions. Ex: edit, cancel, add</td>
    </tr>
    <tr>
        <td>Standard</td>
        <td><img src="https://user-images.githubusercontent.com/8154915/76531827-0faaed00-6476-11ea-89a7-f03a31455b32.png"/><br/>class="btn btn-primary"</td>
        <td><img src="https://user-images.githubusercontent.com/8154915/76531857-19cceb80-6476-11ea-808e-9db1241854e3.png"/><br/>class="btn btn-outline-primary"</td>
    </tr>
    <tr>
        <td>Negative<br/>Usage: destructive actions. Ex: cancel, delete</td>
        <td><img src="https://user-images.githubusercontent.com/8154915/76531882-22bdbd00-6476-11ea-8b8f-9c62dce22ea1.png"/><br/>class="btn btn-danger"</td>
        <td><img src="https://user-images.githubusercontent.com/8154915/76531924-310bd900-6476-11ea-81b0-a440bdc722a7.png"/><br/>class="btn btn-outline-danger"</td>
    </tr>
</table>

A button for an *indirect* action — one that leads to an intermediate step before the action is carried out — has a label followed by an ellipsis:

<img src="https://user-images.githubusercontent.com/8154915/74410173-bf217f00-4e38-11ea-98b2-918857b876cd.png" alt="Indirect action button"/>

Where buttons go:

* buttons are placed to the right of the object they act on (delete, edit, …);
* the save button is at the bottom right of the object concerned, in sticky position so it stays visible on an editor page, and always paired with a cancel button on its left.

<img src="https://user-images.githubusercontent.com/8154915/76735507-4ed28a00-6765-11ea-8d18-8c03ab570d5c.png" alt="Save and cancel buttons"/>

## Form design

These three aspects are driven by the JSON schema of the resource — see the [JSON schema guidelines](../data-model/jsonschema.md).

### Description

JSON schema field: **description**

* Displayed as a tooltip when hovering over the name of a field.
* Use it only when it is useful.
* Goal: the user understands what goes into the field. It is simplified, in-context help.
* For cataloguing: give the RDA toolkit extracts and the MARC equivalences.

![Description example](https://user-images.githubusercontent.com/8154915/74410509-89c96100-4e39-11ea-8225-02b3ae092ba4.png)

### Placeholder

JSON schema field: **placeholder**

A placeholder is the light grey text inside an input field, which disappears as soon as something is typed.

* Use it only when it is useful.
* Goal: the user knows **how**, in what form, to enter the data.
* Use it only for examples of allowed values or of formatting.
* Prefix it with the word "Example", so it is not mistaken for an already entered or default value.
* For cataloguing: give examples or RDA terms when they are only recommendations. A field with a closed list of accepted values gets a drop-down menu and needs no placeholder.

![Placeholder example](https://user-images.githubusercontent.com/8154915/74410602-c432fe00-4e39-11ea-9df3-e49b8b6ced10.png)

### Validation messages

JSON schema field: **validation / messages**

A validation message appears in red, next to the field it applies to. It can only exist if a constraint was defined in the data model — a `pattern` (e.g. e-mail), a data type (e.g. a 4-digit date) or a required field.

![Validation example](https://user-images.githubusercontent.com/8154915/75450742-a7391780-596f-11ea-965d-84751b69621b.png)
