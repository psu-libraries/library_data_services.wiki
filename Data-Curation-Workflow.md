The general workflow is pretty straightforward. I think of it as five stages. That being said, steps **1** and **2** can vary a lot and depending on the data can be fairly complicated. Additionally, the details vary a lot and therefore it is necessary to be adaptive and creative sometimes for the first two steps.

## 1. Ingest
There are three primary ways we get content into ScholarSphere, through the User Interface, facilitated through Box and via manual transfer. 

### Ingest via the User Interface

This is the most common method and preferred methods. Users can either upload files from their local disks or use a cloud service such as Box. Box has slightly larger upload limits. Currently these will sometimes fail silently. ScholarSphere generates a weekly report of all the uploads that you can use to see what has been uploaded.

### Facilitated Ingest

Often users will ask for help uploading files. This could be either because they had problems trying to use the UI or sometimes they just feel they need help. The easiest way is to ask them to upload the content to Box and give you access. Then you can look at the contents, file size and numbers. Sometimes some reorganization will help the upload process, sometimes it takes a couple tries. These will be initiated either when you notice some uploads have failed, or if the user contacts you for help.

### Manual Transfer

For very large datasets with a lot of files or large files, the easiest thing to do is to transfer the files manually. With the recent migration from using Fedora to store binaries to storing them on the a file system this should be even easier. The details really vary with each instance, depending on what the content are, where the user has them stored etc. Sometimes the files exist on a server where they can be downloaded, sometimes a hard disk needs to be walked around. These will be initiated either when you notice some uploads have failed, or if the user contacts you for help.

## 2. Verification

Verify that the files are uploaded successfully. For very large datasets you might just verify a subset of files unless you find failures. A failed upload will still get a record and in may ways appear successful. However, the file size will be zero, and it will not usually have the file characterization data associated with it. 

> *NOTE: * Automating this would be a good thing.

You can also do a quick scan of the quality of the data in regards to its organization and documentation. Note any unusual file formats, or formats that will require attention (i.e. Excel files that need conversion to CSV). Also note if there is a README uploaded with the content, if there are data dictionaries, and if any analysis code is included.

## 3. Triage and Planning

Datasets can be categorized into three groups:

>    1. Require little or no attention, the user has done an adequate job organization and describing their data.
>    2. The user has done a reasonable job organizing and curating their data, but still requires significant curation.
>    3. The data is nearly beyond hope due to lack of organization, use of very obscure file types etc.

Group 2 is by far the most common and also where you should spend most of your effort.

It is often useful to open up a GitHub ticket and start making a plan there, noting what changes are recommended for the dataset. Also create README, data dictionary and any other additional files at this point.

## 4. Curation

## 5. Request Information and Changes

## 6. Verification Finalization