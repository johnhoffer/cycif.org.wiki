Here's how to update an existing interactive exhibit.

open `_data/config-{PAPER}/{DATASET}.yml` for a dataset from any paper.


At minimum, the `yml` file should have:
```
Exhibit:
  Name: LUNG_3
  Audio: /assets/audio/speech_20190918200819525.mp3
  Header: |
    Representative t-CyCIF image of a squamous cell carcinoma of the lung stitched together using ASHLAR software from 132 fields using a 40X/0.6NA objective.
  Footer: |
    #### Figure from:
    Du and Lin et al, 2019 (submitted) 
  Images:
    - Name: i0
      Description: 'Lung 3 - Du and Lin et al, 2019 (submitted)'
      Path: https://s3.amazonaws.com/www.cycif.org/Nature-protocol-2019/LUNG_3
      Width: 14448
      Height: 11101
      MaxLevel: 4
  Layout:
    Grid:
      - [i0]
  Groups:
    - Path: 0___DAPI 1---22___CD45---33___IBA1---14___KERATIN---34___ASMA
      Name: Structural Components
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
  Stories:
```