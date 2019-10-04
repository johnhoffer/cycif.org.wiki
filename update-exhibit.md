Here's how to update an existing interactive exhibit.

open `_data/config-{PAPER}/{DATASET}.yml` for a dataset from any paper.

### Basic Structure

The `yml` file should have a basic structure like this:

```
Exhibit:
  Images:
    - Name: i0
      Description: ***
      Path: https://s3.amazonaws.com/www.cycif.org/***/***
      Width: ***
      Height: ***
      MaxLevel: ***
  Layout:
    Grid:
      - [i0]
  Groups:
    - Path: ***
      Name: ***
      Colors:
        - ***
        - ***
        ...
      Channels:
        - ***
        - ***
        ...
  Masks:
    - ***
    ...
  Stories:
  - Name: ***
    Waypoints:
    - Name: ***
    ...
  ...
```

In the above example, *** and ... differ for each dataset.

### Header and Footer

```
Exhibit:
  Audio: ***
  Header: |
    ***
  Footer: |
    ***
```

Right under the `Exhibit` label at the top of the file, you can add an `Audio` path and a matching `Header` text. These will only display on the overview page that accompanies the outline of all stories you configure in the `yml` file. You can add `Footer` text to appear at the bottom of each waypoint in all stories.

### Stories and Waypoints

On the web, navigate to the page you usually use to view your dataset, but with `?edit` added to the end of the page name. For example: `www.cycif.org/featured-paper/{PAPER}/figures/osd-{DATASET}?edit`. The interface should look similar to the below screenshot.

![](https://i.imgur.com/HeBzNO4.png)

Fill out `{NAME}` with a few words and `{DESCRIPTION}` with a multi-line narrative. You can fill out `{ARROW TEXT}` with a few words to accompany the arrow created with the `{ARROW}` button. You can also select regions in the image with the `{CUSTOM SHAPE}` or `{BOUNDING BOX}` buttons. 

Below "select a marker group" or "add a data layer", you can select marker groups or data layers to make available to the user at the waypoint. The editor will then show you separate lists below the white dropdown menu. You can use these lists to set one marker group or many data layers to be the defaults for your waypoint.

You should click `COPY` and then paste the snippet after `Waypoints` in the `yml` file. Here is an example of what that should look like:

```
  Stories:
  - Name: test
    Waypoints:
    - Zoom: 0.4988
      Pan:
        - 0.6508
        - 0.5
      Arrow:
        - -100
        - -100
      ArrowText: ''
      Polygon: Q
      Group: Structural Components
      Description: ''
      Name: Untitled
      Overlay:
        x: -100
        y: -100
        width: 1
        height: 1
      ActiveMasks: []
```