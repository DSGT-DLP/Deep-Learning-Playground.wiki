# **Pretrained Models (`/backend/pretrained.py`)**

The file provides the functionality to use established model architectures (like resnet, vgg) as well as already obtained weights and biases to train on the user's image dataset. The trained metrics are updated at `backend/dl_results.csv`, and a .pth file is generated at `frontend/playground-frontend/src/backend_outputs/my_deep_learning_model.pth`

The image dataset needs to be in a zipped folder with the following structure -- `root/train/class1/xxx.png root/train/class2/yyy.png` `root/valid/class1/123.png` `root/valid/class2/img.png` ... Example zipped file for this is `tests/zip_files/double_zipped.zip`

### Endpoints
-   `train()`: trains, saves train_loss, valid_loss and outputs a .pth file
-   `get_all()`: returns all models supported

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
        train_transform = [torchvision.transforms.Resize((224, 224)), torchvision.transforms.ToTensor() ] ## Do NOT add torchvision.transforms.Compose()
    ) 
```

### Possible cases of errors:
1. train_loss or valid_loss have nan values => batch size is greater than the size of dataset
2. Some errors can be traced [here](https://github.com/karkir0003/Deep-Learning-Playground/blob/ac298ab3c1c28c6d7e342a482363f9428d286b9f/backend/dataset.py#L63)
3. ViT models are not fully compatible YET

if you face any other error please tag @vidushiMaheshwari to it.
