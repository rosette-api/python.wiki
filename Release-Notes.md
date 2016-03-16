## Critical Changes ##
These are modifications since the previous release that require changes in your calls to the binding.

### 0.10.0 ###
* Functions `translate_name()` and `matched_name()` have been deprecated and replaced with `name_translation()` and `name_similarity()` to represent the respective RosetteAPI endpoint name changes. 


## Internal Changes ##
These changes should not require modifications to your bindings calls, but represent major internal changes, often correlating to Rosette API functional changes indicated [here](https://developer.rosette.com/features-and-functions#introduction).


### 0.10.0 ###
* The `unit`, `contentType`, and `contentBytes` input parameters have been removed. Base64-encoded input should be sent as an input file.
* The `X-RosetteAPI-RequestId` and `X-RosetteAPI-ProcessedLanguage` values have been added as response headers, which can be accessed by the function


