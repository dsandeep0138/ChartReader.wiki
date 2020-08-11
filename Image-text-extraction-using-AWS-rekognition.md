In this wiki page, we will understand how to use AWS Rekognition to extract text from the image.

Input for AWS Rekognition can be either an image stored in S3 or a bytes image. Below I have used bytes as an input. Use ``boto3`` to get rekogniton client and invoke ``detect_text`` by passing Bytes as input. 

```python
import cv2
import boto3

client = boto3.client('rekognition')

image = cv2.imread(filename)
_, im_buf = cv2.imencode(".png", image)
        
response = client.detect_text(
    Image = {
        "Bytes" : im_buf.tobytes()
    }
)
```

In ``response`` output, ``TextDetections`` would list all the detections in the image. Each element in the ``TextDetections`` contains the detected text, confidence, bounding box and polygon coordinates. We can consider only the texts that have confidence >= 80. Get the bounding box coordinates (and width, height) by appropriately multiplying with image height and width. Finally, draw the bounding box using opencv

```python
texts = response['TextDetections']
image_height, image_width, channels = image.shape

for text in texts:
    if text['Type'] == 'WORD' and text['Confidence'] >= 80:
        box = text['Geometry']['BoundingBox']

        left = image_width * box['Left']
        top = image_height * box['Top']
        width = image_width * box['Width']
        height = image_height * box['Height']

        cv2.rectangle(image,
            (int(round(left)), int(round(top))),
            (int(round(left + width)), int(round(top + height))),
            (255, 0, 0),
            2)
```