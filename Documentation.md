# **Pretrained Models (/backend/pretrained.py)**

The file provides the functionality to use established model architectures (like resnet, vgg) as well as already obtained weights and biases to train on the user's image dataset. The trained metrics are updated at backend/dl_results.csv, and a .pth file is generated at frontend/playground-frontend/src/backend_outputs/my_deep_learning_model.pth

The image dataset needs to be in a zipped folder with the following structure -- root/train/class1/xxx.png root/train/class2/yyy.png root/valid/class1/123.png root/valid/class2/img.png ... Example zipped file for this is tests/zip_files/double_zipped.zip

Method train() is the main method to be called for training. Method get_all() gives the model_name for the supported models (in progress, not all are supported YET).

### Possible cases of errors:
1. train_loss or valid_loss have nan values => batch size is greater than the size of dataset
2. 

The weights, biases and architectures are obtained through [timm](https://github.com/rwightman/pytorch-image-models/tree/master/timm/models) and [pytorch](https://pytorch.org/vision/stable/models.html) libraries. The models are trained through fastai (another library). Fastai has a direct compatibility with pytorch models, however wwf is used to connect timm models with fastai library.

