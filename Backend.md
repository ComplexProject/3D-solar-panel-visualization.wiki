# The Backbones
---

## Docker
The backend uses Docker to ensure modularity and provide accessible API endpoints. By containerizing each component, we can break the system into smaller, independent modules that work together to form the complete application. This approach avoids relying on a single large file and instead keeps the logic organized within separate containers, each responsible for its own specific function.

### env file
The Docker containers will use the following default ports:

``` bash
API_PORT=8501
ROUTER_STRATEGY=8502
PYTHON=8503
MATLAB=8504
SAVED_DATA=8505
```
This will ensure that even if the developer does not specify any ports the docker will run smoothly, and will not have any issues

### Docker compose
All of the docker containers are set up in a `.yml` file:
``` yml
services:
python:
	env_file:
		- .env
		container_name: python
		build: ./pythoncalls
		ports:
		- "${API_PORT}:${API_PORT}"
		volumes:
		- ./pythoncalls:/app
		networks:
		- apinetwork
		depends_on:
		- savedata
	savedata:
		env_file:
		- .env
		container_name: savedata
		build: ./savedata
		ports:
		- "${SAVED_DATA}:${SAVED_DATA}"
		volumes:
		- ./savedata:/app
	networks:
		- apinetwork
networks:
	apinetwork:
	driver: bridge
```
This configuration ensures that the containers are properly set up to communicate and collaborate, with each one waiting for the others to be ready before execution begins.

### DockerFiles
In addition we use Dockerfiles to ensure the correct setup of each container.

Example for the python calls container:
```Dockerfile
FROM python:latest

WORKDIR /app
COPY requirements.txt ./
RUN pip install --upgrade pip
RUN pip install -r requirements.txt

COPY . .

EXPOSE ${API_PORT}
CMD uvicorn main:app --host 0.0.0.0 --port ${API_PORT} --reload
```
## FastAPI
FastAPI is a modern, high-performance Python framework designed for building web APIs quickly and efficiently. It’s built on top of Starlette for handling web requests and Pydantic for data validation, combining speed with strong data integrity. One of its key advantages is the automatic generation of interactive API documentation, allowing developers to test and explore endpoints directly through a browser. FastAPI also makes excellent use of Python’s type hints, enabling clear, concise code while reducing errors and simplifying validation. It supports both synchronous and asynchronous programming, making it well-suited for scalable, real-time applications. Overall, FastAPI provides a fast, developer-friendly, and production-ready solution for creating modern backend services.

Here is a basic code that encapsulates the main functionality:
``` python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello, world!"}
```
This is how the whole application functions.

We’ve added a small addition to make sure that docker get’s the optimal ports and fastAPI can be called:

```python
if __name__ == "__main__":
	import uvicorn
	uvicorn.run(app, host="127.0.0.1", port=int(API_PORT))
```
We use uvicorn for this which is a lightweight, high-performance ASGI (Asynchronous Server Gateway Interface) web server used to run modern Python web applications and frameworks such as FastAPI, Starlette, and Django (with ASGI support). It acts as the interface between your Python code and the web, handling HTTP requests and responses efficiently. Built on top of uvloop and httptools, Uvicorn is optimized for speed and can handle asynchronous operations, making it ideal for applications that require real-time communication or high concurrency. In a typical setup, FastAPI runs inside Uvicorn, which serves as the application server that listens for incoming requests and routes them to the appropriate API endpoints.
### Python weather API Calls
#### Imports
First we import all the necessary packages we need:
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import os
import numpy as np
import requests
import time
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed
import threading
import scipy.io
import pickle
import json
```


#### CORS
Then we create the FastAPI app to create the api URLs later, and add CORS functionality for safety reasons. Then we get the port Defined in the env file:
```python
app = FastAPI()

app.add_middleware(
	CORSMiddleware,
	allow_origins=["*"], # adjust in production
	allow_credentials=True,
	allow_methods=["*"],
	allow_headers=["*"],
)

API_PORT = os.getenv("API_PORT", 1000)
```

#### GetData
Our main entry to this is the `/getData` where we do the batch calling of the weather API.

```python
@app.get("/getData")
def getData(
azimuth: int,
slope: int,
ppv_max: int,
latit: float,
longit: float,
year: int
):
```
Here we define what we want from the user to input into the HTTP querry.

We check if the file was already created and if yes, return the file.

```python
combined_file = f"combined_azires_{azimuth}_sloperes_{slope}.pkl"
# EARLY RETURN if combined file exists
if os.path.exists(combined_file):
	print(f">> Combined file already exists: {combined_file}, skipping all computation.")
	with open(combined_file, "rb") as f:
		combined_data = pickle.load(f)

num_slopes = len(combined_data["all_Ppv_data"])
num_azimuths = len(combined_data["all_Ppv_data"][0])
all_Ppv_cell = np.empty((num_slopes, num_azimuths), dtype=object)
all_year_sum_numeric = np.zeros((num_slopes, num_azimuths))

  

for s in range(num_slopes):
	for a in range(num_azimuths):
		hourly = combined_data["all_Ppv_data"][s][a]
		all_Ppv_cell[s, a] = np.asarray(hourly, dtype=float)
	all_year_sum_numeric[s, a] = float(combined_data["all_year_sum"][s][a])

return {
"hourly_shape": all_Ppv_cell.shape,
"yearly_sum_shape": all_year_sum_numeric.shape,
"yearly_sum": all_year_sum_numeric.tolist(),
}
```

Then we set up the parameters for the application:

```python
# =========================
# Simulation Parameters
# =========================
messages = "on"
request_timer = "on"

C = datetime.now()
RunIDString = f"{C.year}-{C.month}-{C.day}-{C.hour}:{C.minute}:{C.second}"

if messages == "on":
	print(f"Run ID: {RunIDString}")
	print("> Start Parameter specification ...")

azimuth_input = azimuth
slope_input = slope
azimuth_res = azimuth
slope_res = slope
Ppv_max = ppv_max

lat = latit
lon = longit
startyear = year
endyear = year
power_wp = 1000

if messages == "on":
	print("> Parameter specification complete.")
```

Then we initialize the parameters for the PV data:
``` python
# =========================
# PV Data Initialization
# =========================

if messages == "on":
	print("> Start initialisation ...")

pvcalculation = 1
output_format = "json"

azimuth_array = np.arange(-90, 91, azimuth_res)
slope_array = np.arange(0, 91, slope_res)

num_azimuths = len(azimuth_array)
num_slopes = len(slope_array)

all_Ppv_data = [[None for _ in azimuth_array] for _ in slope_array]

all_year_sum = [[None for _ in azimuth_array] for _ in slope_array]

all_Ppv_string = f"all_Ppv_data_azires_{azimuth_res}_sloperes_{slope_res}.pkl"

all_year_string = f"all_year_sum_azires_{azimuth_res}_sloperes_{slope_res}.pkl"

taxis = np.arange(1, 8761) # time axis

if messages == "on":
	print("> Initialisation complete.")
```

This code snippet initializes the setup for a photovoltaic (PV) data calculation, preparing all necessary parameters and data structures before performing any simulations. It begins by printing a message if the `messages` flag is set to “on,” indicating that initialization has started. The variables `pvcalculation` and `output_format` define the computation mode and desired output format. Two arrays, `azimuth_array` and `slope_array`, are then created using NumPy to represent the range of solar panel orientations — azimuth angles from -90° to 90° and tilt (slope) angles from 0° to 90°, with step sizes determined by `azimuth_res` and `slope_res`. The code then calculates the number of azimuth and slope values and initializes two 2D lists, `all_Ppv_data` and `all_year_sum`, to later store detailed and annual PV output results for each combination of orientation. It also constructs dynamic filenames, including resolution information, for saving these results as pickle files. A time axis from 1 to 8760 is defined, representing each hour of a year, which will likely correspond to hourly simulation data. Finally, if message logging is enabled, a confirmation message is printed to indicate that initialization is complete.

Then we create a function to call the weather API:
``` python
# =========================
# PVGIS API function
# =========================
def PV_get_pvgis_data(
lat, lon, startyear, endyear, slope, azimuth, power_wp, pvcalculation, output_format
):

base_url = "https://re.jrc.ec.europa.eu/api/v5_2/seriescalc?"
query = (
	f"lat={lat:.6f}&lon={lon:.6f}&startyear={startyear}&endyear={endyear}"
	f"&angle={slope:.1f}&aspect={azimuth:.1f}&pvtechchoice=crystSi"
	f"&peakpower={power_wp/1000:.3f}&pvcalculation={pvcalculation}&loss=14"
	f"&outputformat={output_format}"
)
response = requests.get(base_url + query)
data = response.json()
if isinstance(data, list):
	data = data[0]
return data
```
This retrieves solar energy production data from the PVGIS (Photovoltaic Geographical Information System) API — a service provided by the European Commission’s Joint Research Centre (JRC) for estimating solar energy potential at any geographic location.

The function takes several parameters: latitude (`lat`), longitude (`lon`), start and end years for the data (`startyear`, `endyear`), the panel’s tilt (`slope`) and orientation (`azimuth`), the system’s power rating in watts (`power_wp`), a calculation flag (`pvcalculation`), and the desired output format (`output_format`). Inside the function, it constructs the API request URL by combining a base URL (`https://re.jrc.ec.europa.eu/api/v5_2/seriescalc?`) with a formatted query string containing all these parameters. The API request includes details such as the panel’s angle and aspect, the technology type (`crystSi` for crystalline silicon), the system’s peak power (converted to kilowatts), and a fixed system loss of 14%.

Using the `requests` library, the function sends a GET request to the PVGIS API and retrieves the response in JSON format. If the returned data is a list — which can happen depending on how the API structures its response — the function takes the first element. Finally, it returns the processed JSON data, which typically contains time series information about solar irradiance, temperature, and estimated PV system power output for the specified configuration and location.

``` python
# =========================
# Worker function for parallel calls
# =========================

lock = threading.Lock()

def worker(s, a, slope, azimuth):
	data = PV_get_pvgis_data(
	lat, lon, startyear, endyear, slope, azimuth, power_wp, pvcalculation, output_format
)
hourly = data.get("outputs", {}).get("hourly", None)

if not isinstance(hourly, list) or ("P" not in hourly[0] and "P_ac" not in hourly[0]):
	raise ValueError(f"Malformed PVGIS response for slope {slope}, azimuth {azimuth}")

if "P" in hourly[0]:
	P_array = np.array([h["P"] for h in hourly], dtype=float).reshape(-1, 1)
else:
	P_array = np.array([h["P_ac"] for h in hourly], dtype=float).reshape(-1, 1)

if P_array.shape[0] < 8760:
	P_array = np.pad(P_array, ((0, 8760 - P_array.shape[0]), (0, 0)), mode="constant")

elif P_array.shape[0] > 8760:
	P_array = P_array[:8760, :]

with lock:
	all_Ppv_data[s][a] = P_array
	all_year_sum[s][a] = float(np.sum(P_array))

if messages == "on":
with lock:
	print(f">> Azimuth: {azimuth}, Slope: {slope}")
```

This code defines a worker function named `worker` that is designed to run in parallel threads to speed up the retrieval and processing of photovoltaic (PV) simulation data from the PVGIS API.

At the top, a `threading.Lock()` object named `lock` is created to manage synchronized access to shared data structures when multiple threads are running simultaneously. The `worker` function takes four arguments: two indices (`s` and `a`) that represent the positions of slope and azimuth in the pre-initialized arrays, and the actual `slope` and `azimuth` values.

Inside the function, the PVGIS API is called via the previously defined `PV_get_pvgis_data` function to fetch hourly power output data for a specific panel orientation and location. The response’s `"outputs"` field is accessed to extract the `"hourly"` data, which typically contains hourly power production values under keys like `"P"` or `"P_ac"`. If the response doesn’t match this expected structure, the function raises a `ValueError` to indicate a malformed API response.

Next, the code converts the hourly power values into a NumPy array (`P_array`). If the dataset contains fewer than 8760 hourly entries (the number of hours in a year), it pads the array with zeros to match that length. Conversely, if it contains more, it trims the excess. This ensures uniformity across all datasets.

Using the thread `lock`, the worker safely writes its results to the shared 2D arrays `all_Ppv_data` and `all_year_sum`. The first stores the full hourly power output array, while the second stores the total annual energy production (the sum of all hourly values). Finally, if logging is enabled (`messages == "on"`), the worker prints the current azimuth and slope being processed, again under a lock to prevent overlapping output from multiple threads.

In essence, this function is responsible for fetching, validating, and storing PVGIS data for one orientation combination, and by running many such workers in parallel, the program can efficiently compute solar performance for all possible configurations.

```python
# =========================
# Request PVGIS Data
# =========================
if messages == "on":
	print("> Start requesting data from PV GIS ...")

if os.path.exists(all_Ppv_string):
	print(">> Simulation data already exists and is therefore not requested again.")
	with open(all_Ppv_string, "rb") as f:
		all_Ppv_data = pickle.load(f)
	with open(all_year_string, "rb") as f:
		all_year_sum = pickle.load(f)
	if messages == "on":
	print("> Data request complete.")
else:
	if request_timer == "on":
		start_time = time.time()
	tasks = [(s, a, slope_array[s], azimuth_array[a]) for a in range(num_azimuths) for s in range(num_slopes)]
	max_workers = 30 # API limit: 30 calls/sec
	with ThreadPoolExecutor(max_workers=max_workers) as executor:
		futures = []
		for idx, (s, a, slope, azimuth) in enumerate(tasks):
			futures.append(executor.submit(worker, s, a, slope, azimuth))
			if (idx + 1) % 30 == 0:
				time.sleep(1)

		for future in as_completed(futures):
			future.result()
	
	if request_timer == "on":
		simulation_time = time.time() - start_time
		print(f">>> Requesting the data took {int(simulation_time)} seconds.")
```

This section of code handles the retrieval (or loading) of photovoltaic (PV) simulation data from the PVGIS API, managing both cached data and new API requests. It uses multithreading to request data efficiently while respecting API rate limits.

It starts by printing a message if logging (`messages == "on"`) is enabled, indicating that the data request process has begun. The program then checks if the simulation results already exist locally by looking for the files named in `all_Ppv_string` and `all_year_string`. If those pickle (`.pkl`) files are found, the code assumes that the data was previously downloaded and saved, so it simply loads the stored results into memory using Python’s `pickle.load()` function. This prevents unnecessary API calls and speeds up subsequent runs. Once the cached data is loaded, a confirmation message is printed if verbose mode is active.

If the files do not exist, the program proceeds to request data from PVGIS. If `request_timer` is set to `"on"`, it starts a timer to measure how long the process takes. The variable `tasks` is then created as a list of all possible combinations of slopes and azimuths, each represented by their array indices and actual angle values.

A ThreadPoolExecutor with a maximum of 30 workers is used to handle parallel API requests, matching PVGIS’s rate limit of 30 requests per second. Each task is submitted to the thread pool, where the previously defined `worker` function handles the actual API call and data processing. To avoid exceeding the rate limit, the code pauses for one second (`time.sleep(1)`) after every 30 submissions.

After submitting all tasks, the program waits for all threads to complete using `as_completed(futures)`, ensuring every API call finishes successfully before continuing. Once done, if timing was enabled, it calculates the total duration of the data request process and prints how long it took.

In summary, this code efficiently manages data retrieval by loading cached results when available and parallelizing new API calls when necessary, while respecting API limits and tracking execution time for performance monitoring.

```python
# =========================
# Save as Octave/MATLAB-compatible .mat
# =========================
num_hours = 8760
all_Ppv_cell = np.empty((num_slopes, num_azimuths), dtype=object)
all_year_sum_numeric = np.zeros((num_slopes, num_azimuths))
	for s in range(num_slopes):
		for a in range(num_azimuths):
		hourly = all_Ppv_data[s][a]
		if isinstance(hourly, np.ndarray):
			hourly_array = np.asarray(hourly, dtype=float)
		elif isinstance(hourly, list):
			hourly_array = np.array(hourly, dtype=float).reshape(-1, 1)
		else:
			hourly_array = np.zeros((num_hours, 1))
		
		if hourly_array.shape[0] < num_hours:
			hourly_array = np.pad(
				hourly_array, ((0, num_hours - hourly_array.shape[0]), (0, 0)), mode="constant"
		)
		elif hourly_array.shape[0] > num_hours:
			hourly_array = hourly_array[:num_hours, :]
		all_Ppv_cell[s, a] = hourly_array
		all_year_sum_numeric[s, a] = float(np.sum(hourly_array))
combined_data = {
"all_Ppv_data": all_Ppv_data,
"all_year_sum": all_year_sum
}
combined_file = f"combined_azires_{azimuth_input}_sloperes_{slope_input}.pkl"
with open(combined_file, "wb") as f:
pickle.dump(combined_data, f)
save_pv_and_year(all_Ppv_data, all_year_sum, azimuth=azimuth_input, slope=slope_input)
post_file_to_saveData(combined_file, azimuth_res=azimuth_input, slope_res=slope_input)
return {
"hourly_shape": all_Ppv_cell.shape,
"yearly_sum_shape": all_year_sum_numeric.shape,
"yearly_sum": all_year_sum_numeric.tolist(),
}
```

This code section handles saving the PV simulation results in a format compatible with Octave/MATLAB, storing combined results locally, and optionally posting them to a remote service.

First, it sets up arrays for saving hourly and annual PV outputs. `all_Ppv_cell` is an empty NumPy array of objects sized `(num_slopes, num_azimuths)` to store each orientation’s hourly data, while `all_year_sum_numeric` is initialized as a numeric array of the same shape to store total annual energy. The nested loops iterate over all slope and azimuth combinations, extracting the hourly PV data from `all_Ppv_data`. Each dataset is converted into a NumPy array (`hourly_array`) if it isn’t already, ensuring a consistent numeric format. If the array has fewer than 8760 hours (one year), it is padded with zeros; if longer, it is truncated, guaranteeing all data matches the expected yearly size. The processed hourly data is stored in `all_Ppv_cell`, and the total annual sum is calculated and stored in `all_year_sum_numeric`.

Next, the code prepares a combined pickle file containing both the full hourly data (`all_Ppv_data`) and the yearly sums (`all_year_sum`). This is saved locally with a filename that includes the azimuth and slope resolutions. Two helper functions are then called: `save_pv_and_year()` (likely handling MATLAB `.mat` conversion or additional local saving) and `post_file_to_saveData()`, which uploads the combined file to a remote endpoint (`http://savedata:8505/saveDataFile`) along with parameters specifying the resolutions.

Finally, the function returns a summary dictionary containing the shapes of the hourly and yearly arrays, as well as the numeric yearly sums in list format, providing an easy reference for downstream processing or visualization.

The `post_file_to_saveData()` helper function encapsulates HTTP POST request:`post_file_to_saveData()` handles multipart file uploads along with query parameters, ensuring proper error handling with `raise_for_status()`.

```python
def post_file_to_saveData(file_path: str, azimuth_res=1, slope_res=1):
	endpoint = "http://savedata:8505/saveDataFile"
	with open(file_path, "rb") as f:
		files = {"file": (os.path.basename(file_path), f, "application/octet-stream")}
		params = {"azimuth_res": azimuth_res, "slope_res": slope_res}
		response = requests.post(endpoint, files=files, params=params)
		response.raise_for_status()
		return response.json()
```

In essence, this block finalizes the simulation by standardizing, saving, and optionally sharing the PV data in both human- and machine-readable formats.

### Save data container
### Import
We import all the necessary packages:
```python
from fastapi import FastAPI, UploadFile, File
from fastapi.responses import JSONResponse, FileResponse
import numpy as np
import scipy.io
import pickle
import os
```

#### FastAPI
```python
SAVE_DATA = int(os.getenv("SAVE_DATA", 1000))
app = FastAPI()
```
### saveDataFile
```python
@app.post("/saveDataFile")
async def saveDataFile(file: UploadFile = File(...), azimuth_res: int = 1, slope_res: int = 1):
	try:
		try:
			file_content = await file.read()
			data = pickle.loads(file_content)
		except Exception as e:
			return {"status": "error", "message": f"Failed to unpickle file: {e}"}
		all_Ppv_data = data.get("all_Ppv_data") if isinstance(data, dict) else None
		all_year_sum = data.get("all_year_sum") if isinstance(data, dict) else None
		if isinstance(data, list):
			if all(isinstance(row, (list, np.ndarray)) for row in data):
				all_Ppv_data = data
			else:
				all_year_sum = data
		if all_Ppv_data is None and all_year_sum is None:
			return {"status": "error", "message": "Pickle has neither 'all_Ppv_data' nor 'all_year_sum'"}
		save_dir = "/app/data"
		os.makedirs(save_dir, exist_ok=True)
		saved_files = {}
		if all_Ppv_data is not None:
			all_Ppv_cell = np.array(all_Ppv_data, dtype=object)
			mat_file_ppv = os.path.join(save_dir, f"all_Ppv_data_azires_{azimuth_res}_sloperes_{slope_res}.mat")
			scipy.io.savemat(mat_file_ppv, {"all_Ppv_data": all_Ppv_cell}, do_compression=True)
			saved_files["ppv_mat"] = mat_file_ppv
		if all_year_sum is not None:
			all_year_sum_numeric = np.array(all_year_sum)
			mat_file_year = os.path.join(save_dir, f"all_year_sum_azires_{azimuth_res}_sloperes_{slope_res}.mat")
			scipy.io.savemat(mat_file_year, {"all_year_sum": all_year_sum_numeric}, do_compression=True)
			saved_files["year_mat"] = mat_file_year
		print("> Saved .mat files:", saved_files)
		return {"status": "success", **saved_files}
	except Exception as e:
		return {"status": "error", "message": str(e)}
```
This code defines a FastAPI POST endpoint at `/saveDataFile` that allows clients to upload a pickled file containing photovoltaic (PV) simulation data and saves it as Octave/MATLAB-compatible `.mat` files. The endpoint accepts the uploaded file along with optional azimuth and slope resolution parameters. It first reads the file asynchronously and attempts to unpickle its contents, handling errors gracefully if the file is malformed. The function then extracts two key pieces of data: `all_Ppv_data`, which contains the full hourly PV output arrays, and `all_year_sum`, which holds the total annual PV production. It also handles alternative pickle formats where the data might be a simple list. If neither dataset is found, it returns an error. The endpoint ensures that the target directory (`/app/data`) exists, then saves the hourly and annual data as compressed `.mat` files using `scipy.io.savemat`, converting them to NumPy arrays as needed. Finally, it returns a JSON response indicating success along with the paths to the saved files, or an error message if any exception occurs. In essence, this endpoint acts as a bridge, converting Python pickled PV simulation data into a MATLAB-compatible format for further analysis or storage.

#### getFile

```python
@app.get("/getFile")
async def getFile(filename):
	save_dir = "/app/data"
	file_path = os.path.join(save_dir, filename)
	if not os.path.exists(file_path):
		return {"status": "error", "message": f"File '{filename}' not found"}
```
This code defines a FastAPI GET endpoint at `/getFile` that allows clients to request a file by name from the server. The endpoint takes a single parameter, `filename`, and constructs the full file path by combining it with the directory `/app/data`, where files are stored. It then checks if the file exists at that location. If the file is not found, the endpoint returns a JSON response with an error status and a message indicating that the requested file does not exist. Essentially, this endpoint provides a way for clients to check for or retrieve files stored on the server, while handling missing files gracefully.

#### listSavedFiles

```python
@app.get("/listSavedFiles")
async def list_saved_files():
	save_dir = "/app/data"
	os.makedirs(save_dir, exist_ok=True)
	mat_files = [f for f in os.listdir(save_dir) if f.endswith(".mat")]
	return JSONResponse(content={"saved_files": mat_files})
```
This code defines a FastAPI GET endpoint at `/listSavedFiles` that returns a list of all `.mat` files saved on the server. When called, the endpoint first ensures that the directory `/app/data` exists, creating it if necessary. It then scans the directory for files ending with the `.mat` extension and collects their names into a list called `mat_files`. Finally, it returns a JSON response containing this list under the key `"saved_files"`. This endpoint provides a convenient way for clients to see which MATLAB-compatible PV simulation files are currently available on the server.