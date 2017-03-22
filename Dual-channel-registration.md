In the case where a static channel is available, image registration can be done by:

1. Determining the shifts on the static (red) channel using ```normcorre```/```normcorre_batch```
2. Applying the shifts on the variable channel using the function ```apply_shifts```.

Note that this is not guaranteed to give better results as sometimes static channels can suffer from poor SNR and/or leaking.