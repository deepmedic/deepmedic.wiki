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

## Using the DeepMedic GUI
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

## Using the Preprocessor GUI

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

## GUI Implementation Details

This section is targeted at those who wish to expand and adapt the capabilities of the DeepMedic GUIs, and serves as an introduction to their inner workings.

All graphical interfaces were developed using [PySide2](https://pypi.org/project/PySide2/), the official Python module from the Qt for Python project. 

In their essence the GUIs are forms that the user can fill in to define parameters to train DeepMedic models, to use pre-trained models for inference, or preprocess medical imaging data. These then interact with external back-ends to accomplish these tasks.

The UI's classes are defined and setup in the `ui_*.py` files. The data processing is dealt with by the `*_window.py` files.

### The DeepMedic GUI

The main UI has its own class with two key functions, defined in `ui_mainwindow.py`:
* _setupUi_, which defines the widgets in the UI, and adds them to it;
* _retranslateUi_, which is called at the end of _setupUi_.

Hitting the `Run DeepMedic` button, starts a process running the `./DeepMedic` command with the parameters in the GUI form.

### The Configuration file creation GUIs

These are created dynamically, from the corresponding `deepmedic/frontEnd/configParsing/*Config.py` file, making use of the `ConfigData` class to accomplish this.

These are based heavily on `ConfigWindow` class (`deepmedic/gui/config_window.py`), as well as the auxiliary functions in `deepmedic/gui/config_utils.py`. The specifics of each GUI are defined within the corresponding `*ConfigWindow` (defined in `deepmedic/gui/*_config_window.py`). The classes defined in `deepmedic/gui/*_config_create.py) include the _setupUi_ function that deals with dynamically creating all the fields. 

To expand the capabilities of the creators, the most straight forward way to achieve this would be to define a new widget that includes that function. The `conv_w` widget type is example of this, as the standard PySide widgets don't include a dictionary input, which `conv_w` allows for, consisting of a dictionary of widgets of any kind.

_Limitations: The current training session configuration file creation GUI does not have the ability to use the augmentation scheme introduced in the `feat-augmentation` branch, as these are not based on hard-coded parameters as every other parameter, but rather dynamically, allowing for new augmentations to easily be added, and for parameters of any kind to be used and parsed._

### The Preprocessor GUI

The preprocessor GUI is similar in structure to the config creators, using the `ConfigData` class as a basis to create its forms.]

However, it includes an additional fixed data checking section at the top, and the functions and modules it interacts with are fundamentally different.

Key aspects of the preprocessor are below:
* It makes use of a new `NiftiImage` class (`deepmedic/dataManagement/nifti_image.py`), which is a wrapper around SimpleITK, and performs all the preprocessing functions;
* Data checks are performed using the purposely created `deepmedic/dataManagement/data_checks.py` module;
* The key function in that module is the `data_checks` function, that performs all the checks and outputs the block of text to show the user, and a dictionary of the default settings to normalise and preprocess the analysed data.


