# General
The project implemented the data of **Administrative units in Vietnam** in to **FastAPI** project.

The data objects were implemented on native object instances in python. That is useful to many business, and no limited in the backend application.

These data load by `importlib.load_module()`, this is the runtime dynamic hot load method. That is the safety way for memory using, and make application run stablely.

# Files structure
```
python/fastapi
.
├── app
│   ├── __init__.py
│   ├── main.py  <──────────── The main app running file
│   ├── datafiles
│   │   ├──  __init__.py
│   │   ├── models.py  <────── This is data model file include two class Province and Commune
│   │   ├── provinces.py  <─── Implementation of province/city data list
│   │   └── communes
│   │       ├── __init__.py
│   │       ├── 12370.py  <─── Data of the commune/ward list in Hanoi City
│   │       ├── 12371.py  <─── Data of the commune/ward list in Caobang Province
│   │       ├── 12abc.py* <─── The abc stands for 372 to 401, all digits mean province_id
│   │       ├── 12402.py  <─── Data of the commune/ward list in Cantho City
│   │       └── 12403.py  <─── Data of the commune/ward list in Camau Province
│   ├── routers
│   │   ├── __init__.py
│   │   ├── provinces.py  <─── The router to get province/city data list
│   │   └── communes.py   <─── The router to get commune/ward data list
│   └── requirements.txt  <─── The requirement dependency list
```

# Requirements
This project is require [**FastAPI** [↗]](https://fastapi.tiangolo.com/).

# Installation
Create your [virtual environment [↗]](https://fastapi.tiangolo.com/virtual-environments).
> [!WARNING]
> Just use **ONE** of two methods to install **FastAPI**. Use both of them is **$${\color{red}NOT}$$** needed.

Then install **FastAPI**:
```bash
pip install "fastapi[standard]"
```
or
```bash
pip install -r requirements.txt
```
> [!NOTE]
> You can find file `requirements.txt` in the folder named `python/fastapi`.
# Example
## Clone the sample source
You can get all of the projects using git clone:
```git
git clone https://github.com/AnhKhoaCNTT/DonViHanhChinhVietNam.git
```
Then, you get your local source code in the folder named `python/fastapi`.
## Run it
Open your terminal, activate your virtual environment _(created in step Installation)_. Them, change directory on the folder `fastapi`:
```bash
cd path_to\python\fastapi
```
Run your app with the following command:
```bash
fastapi run
```
or to run on develop mode, using command:
```bash
fastapi dev
```
## Check it
* Open your browser at [http:172.0.0.1:8000 [↗]](http:172.0.0.1:8000).
* To get the list of province/city, browse to [http:172.0.0.1:8000/provinces [↗]](http:172.0.0.1:8000/provinces).
* To get the list of ward/commune in Hanoi City, browse to [http:172.0.0.1:8000/communes/12370 [↗]](http:172.0.0.1:8000/communes/12370).
In that case, `12370` is the `id` of **Hanoi City**.
## Interactive API docs
Open your browser at [http:172.0.0.1:8000/docs [↗]](http:172.0.0.1:8000/docs).
## Alternative API docs
Open your browser at [http:172.0.0.1:8000/redoc [↗]](http:172.0.0.1:8000/redoc).