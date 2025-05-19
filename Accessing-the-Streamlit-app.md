The SpRIT app can be run via the online [web app](https://sprithvsr.streamlit.app/) (hosted by streamlit) or it can be accessed locally.

In both cases, it will run in a browser. [According to Streamlit](https://docs.streamlit.io/knowledge-base/using-streamlit/supported-browsers), streamlit should run in the most recent two versions of the following browsers:
* Chrome
* Edge
* Firefox
* Safari

The SpRIT app is designed for usage on a personal computer. While it will likely work on phones or tablets, the formatting may not work as well on a small screen.

# Web App
The web app can be accessed at the following URL: [https://sprithvsr.streamlit.app/](https://sprithvsr.streamlit.app/).

You must have an internet connection for this to work.

The SpRIT web app is compiled on server hosted by streamlit. It sets up all the environmental variables for you, including python dependencies. To access files on your local computer (for example, when reading in data), these will be uploaded into temporary storage on the virtual server. When saving data, streamlit (and your browser) treats the process as if you were downloading a file.

# Local Access
You may also run the app on your local computer. To do this, you must have the streamlit python package installed (this is a dependency of SpRIT, so if you have SpRIT installed, you should also have streamlit installed).

If you do not have streamlit installed, you can install it just like any other python package:

`pip install streamlit`

Sometimes, it may be helpful to ensure you have the most recent version of streamlit:

`pip install streamlit --upgrade`

After installing streamlit (and SpRIT, see [here](https://github.com/RJbalikian/SPRIT-HVSR/wiki/00.-Getting-Started#setup) for instructions on that), you can now run streamlit using the streamlit command in your terminal:

```bash 
streamlit run "/path/to/your/streamlit_file.py"
```

This will open a browser to (usually) "http://localhost:8501". Your computer will act as a local server that will create the interactive app/website for your use. 

To stop the app when running locally, go back to the terminal where you started your app and type `Ctrl + c`. 

Closing your browser window may or may not send the signal to also stop the app, so it is recommended to always stop the app via the `Ctrl + c` command before closing the browser window in which the app is running, when running the app locally.