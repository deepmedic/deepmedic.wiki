### Installation

Clone the GUI branch from DeepMedic's git repository

```
git clone --branch feat-gui https://github.com/deepmedic/deepmedic && cd deepmedic
```

Install the required libraries

```
pip install -r requirements.txt
```

### Running the GUI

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


