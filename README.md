# MB-Live-Link

a script/addon that you have to install on Maya and Blender

WARNING: this tool is Vibe coded

Installation:
simply place the code into Maya's plugin location Documents\maya\2027\plug-ins   and turn it on from Maya's plugin manager
and install it in blenders preferences addons

recommendations: Maya uses a lot of unnecessary cpu for no reason you can turn on the Limit CPU threads  and put the maya threads to 5 or any number you think doesnt cause you any issue, you can lower the blender threads too but overall the blender thread usage isnt really as bad as maya's (its not cause of the script, maya just uses more cpu for no reason.)

usage:
there are also buttons to make the curves, joints and light visible and invisible on the panel and in the settings window
it renders viewport real time, single frame, animation, with/without motion blur
has bounce light (needs to have the attribute added to the selected lights from the MB Settings > Attributes) light angle/radius settings
and toon (can be edited and turned on and off in each material in the extra material settings)

compatibility:
works with Maya's own attributes, Arnold, and V-ray

some nodes still need to be worked on 
please feel free to tell your suggestions in this server's MB Live Link Suggestions channel ! (or even outside discord honestly)
https://discord.gg/BtjPZFNNXs
<img width="1919" height="942" alt="2026-12-22 00_29_09" src="https://github.com/user-attachments/assets/1c6b5a61-0b34-459c-8b31-4b810d97994c" />

An animation render using the script (Motionblur, Compositor Bloom ON):

https://github.com/user-attachments/assets/03000ff6-22aa-44fd-968d-c879cbd5b71d


An animation render viewport preview (DLSS denoiser, Performance mode, Maya threads 2, Blender threads 6, depth of field, Compositor Bloom ON):

https://github.com/user-attachments/assets/362e2bd0-cab9-4b42-b863-499296aae5e1

