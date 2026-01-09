Very detailed installation instructions (step-by-step):
Python Version: 3.11, last tested under macOS Tahoe 26.1
1. Clone both repos
2. Installation:
	1. Switch into the ogdf root folder
	2. Create a build folder: `mkdir build`
	3. Switch into this folder
	4. Run `cmake .. -DBUILD_SHARED_LIBS=On -DCMAKE_BUILD_TYPE=Release` for a shared library
	5. Build by calling `make -j8`
	6. Wait until done
3. Move out of the ogdf folder
4. Create a new virtual environment: `python3 -m venv venv`
5. Activate the environment `source venv/bin/activate`
6. Switch in the folder with the 2D embedding code
7. Install the requirements: `pip install -r requirements.txt` and wait until done
8. Adapt the paths in the top of `src/graphAlgorithms.py` and in the end of `src/embedGraph.cpp`
9. Run `run.py`. Look for the output folder where you should find an image now.
