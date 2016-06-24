#Wellcome To Digits-Rest API

Digits Menyediakan Rest API untuk mempermudah kita. response dari Digits adalah json,  Yups... Berikut dokumentasi Rest API dari Digits:


*Generated Jun 25, 2015*
##1. find dataset
### `/datasets/<job_id>.json`

> Show a DatasetJob

> 

> Returns JSON when requested:

> {id, name, directory, status}

Methods: **GET**

Arguments: `job_id`

#### How To Use

~~~
#cek your digits IP, dalam hal ini digits saya berjalan di http://0.0.0.0:5000 , lalu gunakan curl pada terminal

$ curl http://0.0.0.0:5000/datasets/id-digits.json

~~~

Location: [`digits/dataset/views.py@15`](../digits/dataset/views.py#L15)

##2. Clasification Dataset Image

### `/datasets/images/classification.json`

> Creates a new ImageClassificationDatasetJob

> 

> Returns JSON when requested: {job_id,name,status} or {errors:[]}

Methods: **POST**

#### How To Use

~~~
#cek your digits IP, dalam hal ini digits saya berjalan di http://0.0.0.0:5000 , lalu gunakan curl pada terminal

$ curl http://0.0.0.0:5000/datasets/id-digits.json

#curl http://0.0.0.0:5000/models/images/classification/classify_one.json -XPOST -F job_id=20160621-205218-1c17 -F image_file=@/home/sendowo/mnist/test/0/00003.png

~~~

Location: [`digits/dataset/images/classification/views.py@217`](../digits/dataset/images/classification/views.py#L217)

##3. Find Status 

### `/index.json`

> DIGITS home page

> Returns information about each job on the server

> 

> Returns JSON when requested:

> {

> datasets: [{id, name, status},...],

> models: [{id, name, status},...]

> }

Methods: **GET**

Location: [`digits/views.py@22`](../digits/views.py#L22)

##4. Show a ModelJob

### `/models/<job_id>.json`

> Show a ModelJob

> 

> Returns JSON when requested:

> {id, name, directory, status, snapshots: [epoch,epoch,...]}

Methods: **GET**

Arguments: `job_id`

Location: [`digits/model/views.py@31`](../digits/model/views.py#L31)

##5. Create New Image Clasification

### `/models/images/classification.json`

> Create a new ImageClassificationModelJob

> 

> Returns JSON when requested: {job_id,name,status} or {errors:[]}

Methods: **POST**

Location: [`digits/model/images/classification/views.py@53`](../digits/model/images/classification/views.py#L53)

##6. Create clasify many
### `/models/images/classification/classify_many.json`

> Classify many images and return the top 5 classifications for each

> 

> Returns JSON when requested: {classifications: {filename: [[category,confidence],...],...}}

Methods: **POST**

Location: [`digits/model/images/classification/views.py@287`](../digits/model/images/classification/views.py#L287)

##7. Classfify one Image
### `/models/images/classification/classify_one.json`

> Classify one image and return the top 5 classifications

> 

> Returns JSON when requested: {predictions: {category: confidence,...}}

Methods: **POST**

Location: [`digits/model/images/classification/views.py@233`](../digits/model/images/classification/views.py#L233)
