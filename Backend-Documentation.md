# About
This page contains documentation for the files in the `/backend` directory of the Github repo. This page is regularly updated when new changes are added to these files.

## **General Dataset Handler (`/backend/dataset.py`)**
This file handles the part where the dataset is read in for training. The user can upload a dataset in the following ways (right now):
* As a URL to the raw csv file
* Directly upload the dataset to the website
* Load in a zipped file (**For image data at least right now**)

### Endpoints
- `read_dataset(url)`: Given URL, generate csv file that's locally stored in order to train the deep learning model
- `read_local_csv_file(file_path)`: Given file path to csv (from user uploading the file), read it in
- `loader_from_zipped(zipped_file, train_transform, test_transform)`: Given a path to zip file, read it in. The zip file structure is explained in "Pretrained Models" section of the page. `train_transform` are set of data transformations to apply to the `/train` folder in the zip file while `test_transform` are set of data transformations to apply to the `/test` folder in the zip file

### Usage
In terms of usage, it's pretty straightforward. Simply invoke the function with the proper parameters and you should be all set. However, we don't actually have the developers directly use this file as other endpoints in the backend call functions from this file on the user's behalf. 

```
train_loader, valid_loader = loader_from_zipped(
    "../tests/zip_files/double_zipped.zip", 
    train_transform=[transforms.ToTensor(),
                        transforms.RandomChoice(transforms=[transforms.ToTensor()])] # do NOT add transforms.Compose. Enter valid transformation sequence
                        )
```

## **Default Data Handler (`/backend/default_datasets.py`)**
Sometimes, the user simply wants to play around with deep learning models without the need to upload a dataset. Our application supplies some default datasets that the user can choose from as an alternative. When the user selects the "default dataset name" from the frontend dropdown (ie: boston housing, california housing, wine, iris, etc), we use `sklearn.datasets` to read in the selected default dataset and return a `pd.DataFrame` for the `dl_trainer` endpoint to use. 

### Example Usage
```
get_default_dataset("iris")
```

## **Evaluation Metrics (`/backend/dl_eval.py`)**
This file contains functions to calculate evaluation metrics. Right now, we have support for computing accuracy for classification problems. 

We call the evaluation functions within `dl_eval.py` from `dl_trainer.py`, but keep in mind that for a function like `compute_accuracy()`, you take in the actual vs. predicted values as `torch.Tensor` format. Note that if your data was somehow in the form of a numpy array, it is relatively straightforward to convert the numpy arrays to `torch.Tensor`. 

## **Pretrained Models (`/backend/pretrained.py`)**

The file provides the functionality to use established model architectures (like resnet, vgg) as well as already obtained weights and biases to train on the user's image dataset. The trained metrics are updated at `backend/dl_results.csv`, and a .pt file is generated at `frontend/playground-frontend/src/backend_outputs/my_deep_learning_model.pt`

The image dataset needs to be in a zipped folder with the following structure -- `root/train/class1/xxx.png root/train/class2/yyy.png` `root/valid/class1/123.png` `root/valid/class2/img.png` ... Example zipped file for this is `tests/zip_files/double_zipped.zip`

A pretrained model is created by cutting an already estabilished architecture model (like resnet) into two or more parts. When the model is cut, it is divided into head and body. The parameters of body are kept the same from where the model is loaded, and the head is trained. 

### Endpoints
-   `train()`: trains, saves train_loss, valid_loss and outputs a .pth file
-   `get_all()`: returns all models supported

### Example Usage
``` 
train(
        zipped_file="../tests/zip_files/double_zipped.zip",
        model_name="xcit_small_12_p8_224_dist",
        batch_size=2,
        loss_func=torch.nn.CrossEntropyLoss(),
        n_epochs=3,
        shuffle=False,
        optimizer=SGD,
        lr=3e-4,
        n_classes=2,
        train_transform = [torchvision.transforms.Resize((224, 224)), torchvision.transforms.ToTensor() ] ## Do NOT add torchvision.transforms.Compose(),
        cut = 2 # cut the model from the second layer. second layer will go the head (can be a list as well)
    ) 
```

### Possible cases of errors:
1. train_loss or valid_loss have nan values => batch size is greater than the size of dataset
2. Some errors can be traced [here](https://github.com/karkir0003/Deep-Learning-Playground/blob/ac298ab3c1c28c6d7e342a482363f9428d286b9f/backend/dataset.py#L63)
3. ViT models are not fully compatible YET

if you face any other error please tag @vidushiMaheshwari to it.

## **Deep Learning Trainer (`/backend/dl_trainer.py`)**
This file is a **very important** file in our codebase. This file is what orchestrates the process of training deep learning models for classification and regression problems. This function provides a general implementation for training a deep learning model in Pytorch epoch by epoch. For each epoch, the following happens:
   * Start timer
   * For each batch in the train loader, do the following
   ** Set gradients to zero for optimization (gradient descent purposes)
   ** Make prediction on the input
   ** Evaluate loss criterion on prediction vs. actual output 
   ** Backpropagation
   ** Update weights
   * Stop the timer
   * Update running list of epoch train time, running list of train loss, running list of test loss

The `dl_trainer` is capable of exporting a file called `dl_results.csv`, which is a table that has each epoch, train loss, test loss, time taken. We also store trained model weights + architecture in the form of ONNX and `.pt` files. ONNX files allow for a user to visualize model architecture on [netron.app](netron.app)

### Example Usage (bit pseudocode-ish)
```
model = nn.Sequential([nn.Linear(4, 10), nn.ReLU(), nn.Linear(10, 20), nn.ReLU(), nn.Linear(20, 3), nn.Softmax()])
train, test = train_test_split(X, y, test_size=0.2)
train_loader, test_loader = get_dataloaders(train, test)
optimizer = torch.optim.SGD()
criterion = torch.criterion.CELoss()
epochs = 10
problem_type = "CLASSIFICATION"
train_deep_model(model, train_loader, test_loader, optimizer, criterion, epochs, problem_type)
```

## **Utility Functions (`/backend/utils.py`)**
This file contains getter functions and functions used to generate data visualizations
### `generate_confusion_matrix(labels_last_epoch, y_pred_last_epoch)`
   * This function generates a confusion matrix based on labels and prediction results returned from the last epoch of training
   * Confusion matrix are only generated for classification problems 
   * `train_deep_classification_model()` from `dl_trainer.py` calls this function
   * This function doesn't return anything, it will save the generated plot as png to a designated directory which will be used to display in the frontend and emailed to the user
### `generate_AUC_ROC_CURVE(labels_last_epoch, y_pred_last_epoch)`
   * This function generates AUC/ROC curves based on labels and prediction results returned from the last epoch of training
   * AUC/ROC curves are only generated for classification problems 
   * This works for multi-class classification as well, it uses a one-vs-all approach so we will have one curve for each class
   * `train_deep_classification_model()` from `dl_trainer.py` calls this function
   * This function returns raw data for the curves which will be passed to frontend to generate an interactive graph
   * The graph is also generated in the backend in addition to the graph generated in the frontend, this is to ensure that the graph can be emailed as png, which needs to be done in the backend