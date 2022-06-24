# LSB_Encoder_Unity

<table>
<tbody>
<tr>
<td><a href="#lsbencoder">LSBEncoder</a></td>
</tr>
</tbody>
</table>


## LSBEncoder

Utility class for encoding data into Texture2D png's using Least Significant Bit Insertion.

### BytesLeft(image, data)

Get's the number of bytes left that can be encoded into the image.

| Name | Description |
| ---- | ----------- |
| image | *UnityEngine.Texture2D*<br>The image to check. |
| data | *byte[]*<br>The data to compare. |

#### Returns

The number of bytes left that can be encoded into the image.

### CanEncode(image, data)

Checks to see if the given data can be encoded into the image.

| Name | Description |
| ---- | ----------- |
| image | *UnityEngine.Texture2D*<br>The image to test. |
| data | *byte[]*<br>The text data to test. |

#### Returns

True if image can be encoded, False if not.

### CanEncode(image, text, encoding)

Checks to see if the given text can be encoded into the image.

| Name | Description |
| ---- | ----------- |
| image | *UnityEngine.Texture2D*<br>The image to test. |
| text | *string*<br>The text data to test. |
| encoding | *System.Text.Encoding*<br>The character encoding of the text. |

#### Returns

True if image can be encoded, False if not.

### DataStoreSize(image)

Get's the number of bytes that can be encoded into the image.

| Name | Description |
| ---- | ----------- |
| image | *UnityEngine.Texture2D*<br>The image to check. |

#### Returns

The number of bytes that can be encoded into the image.

### Decode(image, encoding)

Decode any hidden data inside of the image using Least Significant Bit detection.

| Name | Description |
| ---- | ----------- |
| image | *UnityEngine.Texture2D*<br>The image to decode data from. |
| encoding | *System.Text.Encoding*<br>The character encoding to read as. |

#### Returns

The decoded string data from the image.

### Decode(image)

Decode any hidden data inside of the image using Least Significant Bit detection.

| Name | Description |
| ---- | ----------- |
| image | *UnityEngine.Texture2D*<br>The image to decode data from. |

#### Returns

The decoded data from the image.

### Encode(image, data)

Encodes the given data into the image with Least Significant Bit insertion using the RGB color channels.

| Name | Description |
| ---- | ----------- |
| image | *ref UnityEngine.Texture2D*<br>The image to encode into. |
| data | *byte[]*<br>The data to encode. |

#### Returns

The encoded image data as a PNG format.

### Encode(image, text, encoding)

Encodes the given text into the image with Least Significant Bit insertion using the RGB color channels.

| Name | Description |
| ---- | ----------- |
| image | *ref UnityEngine.Texture2D*<br>The image to encode into. |
| text | *string*<br>The text to encode. |
| encoding | *System.Text.Encoding*<br>The character encoding to write as. |

#### Returns

The encoded image data as a PNG format.
