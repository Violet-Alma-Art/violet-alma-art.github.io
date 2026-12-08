# Violet Alma Art Website

## Adding a new entry portfolio

In any of the files under `/portfolio` you can add a new entry into the grid. The items display in order.

### 1. Add new image to the `/images` folder

### 2. Add new entry in your desired file

A new entry looks like:

```
<div>
    <img
        src="../images/IMAGE NAME"
        class="grid-image"
        onclick="LaunchModal(this)"
        alt="IMAGE ALT TEXT"
    />
    <h3>IMAGE TITLE</h3>
    <p1>IMAGE SUBTITLE</p1>
</div>
```

Add this file under the line `<!-- add new entry below this line -->`.

### 3. (optional) Position preview image

All image previews default to the center of the image. If you would like to arrange it differently, you can add `style="object-position: VALUE` to your image tag.

object-position options:

- top
- bottom
- left
- right
- center

In pratice, this would look like

```
 <div>
    <img
        src="../images/bird2.jpg"
        class="grid-image"
        onclick="LaunchModal(this)"
        style="object-position: left"
        alt="A photo of a watercolor painting of a Redwing Catbird. The bird is perched facing left thorny vine. It's beak is open."
    />

    <h3>Catbird</h3>
    <p1>watercolor</p1>
</div>
```
