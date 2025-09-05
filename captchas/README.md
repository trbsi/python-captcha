#How to use 

1. Run "rename_captchas_to_match_image_value.php" to rename images from "downloaded_images" and put them to processed_images folder.
captcha_names.csv is used for renaming

2. Manually copy files from process_images to ../generated_captcha_images


commands:

- cd captchas

- rm -rf processed_images/*

- php rename_captchas_to_match_image_value.php

- cd ..

- rm -rf generated_captcha_images/*

- cp captchas/processed_images/* generated_captcha_images/

## Download new images

Run download_captchas_from_website.php if you want to add more images, but then you need to be careful NOT to replace images inside downloaded_images folder. Start from last image name (number) and download new images with new names (numbers).
You need to pass argument to download_captchas_from_website.php script