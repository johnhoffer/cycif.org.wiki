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