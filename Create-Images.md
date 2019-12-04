In a command-line shell, enter the following commands.
```
git clone git@github.com:Yu-AnChen/openslide-python.git
cd openslide-python
pip install .
cd examples/cycif
```

Open `render_jpeg_using_csv_full_resolution_only_deepzoom.py`

Set `num_channels` to the number of channels in the input tif file.

Set `csv_path` to point to the location of the input settings file.

Set `input_file_dir` to the directory containing the input tif file.

Set `input_filepaths` to the name of the input tif file.

Execute the image generation script.
```
python render_jpeg_using_csv_full_resolution_only_deepzoom.py
```