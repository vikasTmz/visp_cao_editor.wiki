# Project Title: Markerless model-based tracker CAD model editor

## Project Abstract:
ViSP supports CAD model in `.cao` format or in `.vrml` format which are needed for Markerless 
model-based tracker module. Currently, the creation of `.cao` model formats, which is a 
homemade file format, and its corresponding config files has to be done manually. The goal of 
this project is to automate this process by providing extensive tools to achieve perfect and 
loss-less conversion from existing 3D file formats to `.cao` and also generation from scratch:
- Develop dedicated Blender plugin to edit and convert from classical 3D file format 
(for example `.obj`) to home-made CAD model file format.
- Develop a very simple CAD model viewer and editor that allows to add ViSP MBT 
specific characteristics to a face or a line such as a label or a level of details (`lod`). 

Link to **Visp Gsoc Wiki** : https://github.com/lagadic/visp/wiki/GSoC_2017

Link to **Project Proposal** : [Proposal.pdf](https://storage.googleapis.com/summerofcode-prod.appspot.com/gsoc/core_project/doc/5689602699427840_1491149273_ViSPProposal.pdf?Expires=1503877943&GoogleAccessId=summerofcode-prod%40appspot.gserviceaccount.com&Signature=lVwPs7vdlIAMP1FsnWQyb39r7nifXGT2CaqPyOm%2BBHfZI6hrqmSEu00SVmvh14l3G29avIaZh4nARJZbKyrxkrsMR3AyhHWED%2BYKsUR%2FOxyMQUaNs0Pc9oewdoh2Of6Uasv9h3eDd%2BFgmurfgE4RPnR1yFLPdqtuua9QKfZhXFyMoMtNXOXDYa0pAm1KYhgSGSRXu5%2B8tqovkzbydJQHUSCeOljUlXpU3CZVhmsO40i0TBi99u0tCIOwnLw%2FvqxcP3tSv6MpFMrNecJP7xAaa9HvklPksaKEReBXToBcKDNljZ4OFY79VGpx3GZQFZUjTcCC%2FlI4wL9OoU%2FOxGgx%2Fw%3D%3D)


## Features Implemented during GSoC
**1. Blender Export and Import Plugin.**

This Addon helps to export a blender scene to visp `.cao` format. The Addon consists of a Property panel and a treeview panel.
- The Property panel, named ViSP CAD Properties Panel, is where the user will fill in the primitive details of a particular scene object.
![1](https://user-images.githubusercontent.com/11690674/29746596-4d0dc3b6-8afd-11e7-9907-511358e33bd4.png)


- The treeview panel is where the user will manage (enable, disable, delete) the different primitives.
![2](https://user-images.githubusercontent.com/11690674/29746645-18b09588-8aff-11e7-9fd8-57b678946d0d.png)

**PULL REQUEST for Export Addon**: [Commits](https://github.com/lagadic/visp_cao_editor/pull/16/commits) [Conversation](https://github.com/lagadic/visp_cao_editor/pull/16)

**PULL REQUEST for Import Addon**: [Commits](https://github.com/lagadic/visp_cao_editor/pull/18)

_Tested on Blender Version: 2.69, 2.76 and 2.78._

**Improvements and future work:** _to be filled_

**2. Qt based CAO Model Editor.**

This section consisted of building a desktop cross-platform cao model editor. Qt was chosen as the framework. 
Features:
- Model Viewer.
- Import & Export CAO models.
- Add `lod` parameters.
- Generate XML config file and XML editor.
- Load & save `QCamera` properties from XML file.
- Choose `init` points.

![1](https://user-images.githubusercontent.com/11690674/29752061-79723eba-8b74-11e7-869f-92d589a93e75.png)
![2](https://user-images.githubusercontent.com/11690674/29752062-79b8441e-8b74-11e7-9ea4-1b4e94f25910.png)

**PULL REQUEST 1 for Qt Application**: [Commits](https://github.com/lagadic/visp_cao_editor/pull/20/commits) [Conversations](https://github.com/lagadic/visp_cao_editor/pull/20)

**PULL REQUEST 2**: [Commits](https://github.com/lagadic/visp_cao_editor/pull/23/commits) [Conversations](https://github.com/lagadic/visp_cao_editor/pull/23)

_Tested on Qt Version: 5.9.1_
**Improvements and future work:** _to be filled_

