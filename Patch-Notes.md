# [Release 1.0](https://github.com/se310-t6/politicry/releases/tag/v1.0.0) (3pm, Friday 30 September)
**Authors:** Destiny Li, Kiran Chung, Kyle Hensel, Zihan Zhong

## New Features

### Support for Twitter
When enabled, Politicry will detect and blur out Twitter posts containing unwanted words. 

![image](https://user-images.githubusercontent.com/78716153/193818617-76131ac3-f43c-41ef-96a7-d4ac7e28c5ba.png)

### Support for Instagram
When enabled, Politicry will detect and blur out Instagram posts containing unwanted words (in the post text or image caption). 

![image](https://user-images.githubusercontent.com/78716153/193818722-21a2f12d-c150-4726-9a7c-7efc3df89180.png)

### Editable Keywords
The Edit Blocked/Allowed button will now open an editable text area with the currently saved list of keywords. Each word is separated by a comma. Saving the keywords will update the purple keyword tags. 

| Keyword tags | Editable text area |
| -------------| ------------------ | 
| ![normal](https://user-images.githubusercontent.com/78716153/194277126-c9e9349d-b174-4efa-9e2b-ad21ba1b1eac.png) | ![edit](https://user-images.githubusercontent.com/78716153/194277195-0a3d9f81-2f11-4d47-a917-13d965859504.png) |

### Report Button
There is now a link in the extension footer so users can report any issues (e.g. incorrect detections) they are experiencing. This currently leads to the [issue tracker](https://github.com/se310-t6/politicry/issues).

![report](https://user-images.githubusercontent.com/78716153/194277046-6bd2b5c7-a697-4403-8b9a-8668bd8cc841.png)

## Bug Fixes
* Fixed a bug where the previously configured toggle states did not save when the extension was reopened. 
* Fixed a bug where the detection was always enabled, regardless of the configured toggle state. 
* Fixed a bug where post detection did not consider the user’s chosen blocked keywords. 
* Fixed a bug where the linked elements in the extension did not redirect when clicked. 
* Fixed a bug where long keywords would overflow instead of truncate/ellipsize. 
* Fixed a bug where a warning would show when adding the extension to Chrome. 
* Fixed a bug where an unreleased/unimplemented section would show at the bottom of the extension. 

# Release 2.0 (11:59pm, Tuesday 18 October)
**Authors:** Destiny Li, Kiran Chung, Kyle Hensel, Zihan Zhong

## New Features
### politicry.com/report
Instead of opening the repository issue tracker, the “Report an issue” button (located in the extension footer) now opens up [politicry.com/report](http://politicry.com/report). Input fields are automatically filled in with the current extension settings and other device-specific information. Submitting the form will send an email to [support@politicry.com](mailto:support@politicry.com) and our support team will review the issue(s) raised.

![form](https://user-images.githubusercontent.com/78716153/194278039-5ea254b4-7a0e-482a-84c4-aaf5b46e3520.png)

### politicry.com/help
The added help page contains instructions on how to set up and use the extension. The `Help & Documentation` button in the extension footer now links to this page. This will help users more quickly learn how to use the extension.

![image](https://user-images.githubusercontent.com/78716153/194737749-785edbda-282c-4ce8-91aa-531159e0d7f8.png)

## Bug Fixes
N/A

## Layout Refactor

TODO: explain the refactor (will add this after the test)

### Screenshots
The screenshot below demonstrates what the extension would look like if more platform toggles were added. 

![image](https://user-images.githubusercontent.com/78716153/193820122-45ed1836-bc82-4e3d-b45b-e52bd23923fe.png)

The screenshot below demonstrates what the extension would look like if the width and height of the popup window was increased. 

![image](https://user-images.githubusercontent.com/78716153/193820621-535d7651-c90c-45fb-90d1-15b38923d3df.png)

