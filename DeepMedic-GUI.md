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

Once the GUI is open it should look like this:

<img src="https://i.imgur.com/QbgJzv5.png" alt="DeepMedic GUI" width="450"/>

### Running DeepMedic in the GUI

Running DeepMedic through the GUI is simple and intuitive. 

For it, you simply need to indicate the paths to the configuration files you wish to use. You can use the system search box by clicking the `Search` button. You can also create or modify your configuration files by manually editing the text files, or by clicking the `Create` button next to the input field.

You can choose between `Train` and `Test` sessions, for training a new model, or using an existing model for inference on your own data. The latter requires a `Model Checkpoint` to be given, that matches the model in the model configuration file. When in `Train` mode, the `Model Checkpoint` field is optional, and allows you to continue training an existing model. If this field is empty in `Train` mode, a new model will be trained from scratch.

If you wish to run DeepMedic on the GPU make sure that you have the appropriate [CUDA toolkit](https://developer.nvidia.com/cuda-toolkit) version installed in your system (check which versions are compatible with each Tensorflow version [here](https://www.tensorflow.org/install/source#tested_build_configurations).). Additionally fill the `Device number` field with the GPU number. You can check which GPUs are available in your system by running the `nvidia-smi` command.

Clicking the `Run` button will run DeepMedic with the specified configurations, and the console output will appear on the black rectangle at the bottom of the window. **Do not close the GUI window or DeepMedic will stop running.** Running DeepMedic through the GUI is equivalent to running the `./deepMedicRun` command. If you wish to run it in the background, you can use the GUI to generate the configuration files and pre-process your data, and use the command line tool to run DeepMedic.

### Creating configuration files using the GUI

The configuration creation windows look like the following:

<img src="https://i.imgur.com/kcBtGor.png" alt="Create Train Config" width="450"/><img src="https://i.imgur.com/mjji6es.png" alt="Create Model Config" width="450"/>

You can use the example configuration files distributed with DeepMedic and adapt them to your needs. You can open/load these files through the menu bar (`File > Open/Load`), or through the shortcuts `Ctrl + O` or `Ctrl + L` (`⌘ + O` and `⌘ + L` on MacOS). Equivalent menu options and shortcuts exist for saving the configuration files.