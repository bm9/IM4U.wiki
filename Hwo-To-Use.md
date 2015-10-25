Editing...
and, English is not good.. 

# Feature

* Additional morph animation from vmd to animation-asset(override).

## Experimental

* import skeleton asset( from pmd/pmx format)
* import animation(motion and morph) from vmd file  
-> but, ik-bone(mmd) is not implement in this plugin...(>_<)    

# How to use this plugin

Please enable plugin "IM4U" in your PJ.

## Additional Morph To Animation-Assets

add only morph curve.

e.g.  For animation(without morph) import FBX(with animation, ignore morph-anim)

1. Prepare the asset that is the target

target skeleton and animation asset in ue4 your PJ.

2. import vmd file ( D&D)

3. select target skeleton assets and base-animation asset.  
※caution: override animation-assets 

4. select ok

# trouble shooting 

* imported animation-assets is always in t-pose/A-pose...

A.) do not match between bone/morph name in skeleton-asset and bone/morph name in vmd file.  
-> Please create discretionary data table(csv) for import vmd file.





