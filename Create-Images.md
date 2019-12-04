In a command-line shell, enter the following commands.
```
git clone git@github.com:Yu-AnChen/openslide-python.git
cd openslide-python
pip install .
pip install numpy
pip install pytiff
pip install matplotlib
pip install pyaml
```

Then
```
cd examples/cycif
```

Open `render_jpeg_using_csv_full_resolution_only_deepzoom.py`

Set `num_channels` to the number of channels in the input tiff file.

Set `csv_path` to point to the location of the input settings file.

Set `input_file_dir` to the directory containing the input tiff file.

Set `input_filepaths` to the name of the input tiff file.

Finally, execute the image generation script.
```
python render_jpeg_using_csv_full_resolution_only_deepzoom.py
```

Then, upload the resulting `rendered` folder contents to your preferred image hosting provider (such as AWS S3).