## Getting Started
### Installation

Clone the GUI branch from DeepMedic's git repository

```
git clone --branch feat-gui https://github.com/deepmedic/deepmedic && cd deepmedic
```

Install the required libraries

```
pip install -r requirements.txt
```

### Starting the GUI

To start the GUI run the following command:

```
python gui.py
```

To run only the preprocessing unit:

```
python preprocess.py
```

If you wish to run any of the graphical interfaces over an ssh connection you'll require either the `-X` or the `-Y` flags on the ssh command

```
ssh user@server -{X,Y}
```

## The DeepMedic GUI
### Running DeepMedic in the GUI

Once the GUI is open using the `python gui.py` command it should look like the following:

<img src="https://i.imgur.com/QbgJzv5.png" alt="DeepMedic GUI" width="450"/>


Running DeepMedic through the GUI is simple and intuitive. 

For it, you simply need to indicate the paths to the configuration files you wish to use. You can use the system search box by clicking the `Search` button. You can also create or modify your configuration files by manually editing the text files, or by clicking the `Create` button next to the input field.

You can choose between `Train` and `Test` sessions, for training a new model, or using an existing model for inference on your own data. The latter requires a `Model Checkpoint` to be given, that matches the model in the model configuration file. When in `Train` mode, the `Model Checkpoint` field is optional, and allows you to continue training an existing model. If this field is empty in `Train` mode, a new model will be trained from scratch.

Clicking the `Run` button will run DeepMedic with the specified configurations, and the console output will appear on the black rectangle at the bottom of the window. **Do not close the GUI window or DeepMedic will stop running.** Running DeepMedic through the GUI is equivalent to running the `./deepMedicRun` command. If you wish to run it in the background, you can use the GUI to generate the configuration files and pre-process your data, and use the command line tool to run DeepMedic.

### Running DeepMedic on a GPU

If you wish to run DeepMedic on a GPU make sure that you have the appropriate [CUDA toolkit](https://developer.nvidia.com/cuda-toolkit) version installed in your system (check which versions are compatible with each Tensorflow version [here](https://www.tensorflow.org/install/source#tested_build_configurations).). Additionally fill the `Device number` field with the GPU number. You can check which GPUs are available in your system by running the `nvidia-smi` command.

### Creating configuration files using the GUI

The configuration creation windows look like the following:

<img src="https://i.imgur.com/kcBtGor.png" alt="Create Train Config" width="450"/><img src="https://i.imgur.com/mjji6es.png" alt="Create Model Config" width="450"/>

You can use the example configuration files distributed with DeepMedic and adapt them to your needs. You can open/load these files through the menu bar (`File > Open/Load`), or through the shortcuts `Ctrl + O` or `Ctrl + L` (`⌘ + O` and `⌘ + L` on MacOS). Equivalent menu options and shortcuts exist for saving the configuration files.

## The Preprocessor GUI

Once the Preprocessor GUI is open using the `python preprocess.py` command it should look like the following:

<img src="https://i.imgur.com/JZNRQpk.png" alt="Preprocess Window" width="450"/>

A key feature of the Preprocessor is the ability to run data checks on the input data, and suggest standard values to preprocess it such that it will be compliant with DeepMedic's input requirements. Inputs should be a csv with the following columns: 

- `Channel_##`, with the file path for channel ##,
- `Mask` - with the ROI mask file path (optional),
- `Target` - with the groundtruth target file path (optional),
- `Id` - with the subject ID (optional).

Clicking the `Run Data Checks` button will run all the checks on the data. Once the check is finished, a detailed text output is shown, with the errors and warning resulting from the analysis, as well as feedback with suggested parameters to correct for these. Further, a new button will appear that will fill all the relevant fields with the standard suggested values. After filling in the output parameters, clicking the `Preprocess` button at the bottom of the page will preprocess and save all the input data. This means that this GUI enables data standardisation at the distance of 3 clicks.

The Preprocessor offers the following customisable preprocessing steps:

- **Orientation Normalisation** to standard radiology view,
- **Resampling** to any given pixel spacing,
- **Resizing** at intra- and inter-subject levels via cropping and/or padding,
- **Recentring** images to a ROI centre of mass,
- **Data Type Conversion** to most data types (e.g. float32, uint8),
- **Mask Creation** via upper-/lower-bound thresholding,
- **Image thresholding** using upper- and/or lower-bounds,
- **Intensity normalisation** from any to any range.

Additional information regarding every input field can be accessed by hovering the mouse over the information button <img src="https://i.imgur.com/JDf9REj.png" alt="Information Button" width="20"/>.

You can save, load, and edit preprocessing configurations by accessing the menu bar options. Recommended example configurations for some tasks are distributed with DeepMedic, which can easily be loaded and applied to different data. Configurations can also be saved using the `Save Configuration File` button at the end of the form.
