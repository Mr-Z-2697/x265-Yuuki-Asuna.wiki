# a
1. **UNALIVE THE PROCESS IMMEDIATELY WHEN ANY ERROR OCCURS**.
1. Return error when not all frames are encoded. (from AkarinVS)  
1. The custom tunes of original Yuuki mod are removed.  
1. The GOP-wise segmentation output is changed to my preference (now output files should be binarily concateanted instead of read by specific tool).  
1. The SEI parameters information is reordered.  
1. The progress and summary display is changed.  
1. The compliance of specification check of hdr10-opt feature is essentially removed (warning instead of force disabling).  
1. Slightly modified hdr10-opt feature to make it compatible with bitdepth 8 and 12.  
1. [Removed unnecessary loop in cutree frame duration calculation](https://github.com/Mr-Z-2697/x265-Yuuki-Asuna/commit/e05d11ef54869a219fd20ab2715f66225b51ee7f).    
# ?
1. Custom preset: slowxx. It's based on preset slow. xx means plus plus (as in cxx) definitely not some weirdo that calls himself x_x.  
1. [Custom tunes](https://github.com/Mr-Z-2697/x265-Yuuki-Asuna/wiki/Key-differences#some-explanation-of-custom-tunes):  
* f ff fff ffff fffff ffffff fffffff ffffffff fffffffff ffffffffff fffffffffff ffffffffffff fffffffffffff ffffffffffffff fffffffffffffff ffffffffffffffff fffffffffffffffff ffffffffffffffffff (18 levels)  
* e ee eee eeee eeeee eeeeee eeeeeee eeeeeeee eeeeeeeee eeeeeeeeee eeeeeeeeeee eeeeeeeeeeee eeeeeeeeeeeee (13 levels)  
* vq1 vq2 vq3.  

1. New aq-modes: 2523 2524 2525. (and 5 from folks) (and aq-bias-strength)  
* 2523: aq-mode 1 with dark bias from aq-mode 3.  
* 2524: block-wise compare between aq-mode 1 and 2 and choose lower qp.  
* 2525: aq-mode 2524 with dark bias.  
They are for high bitrate encoding.  

---
### Some explanation of custom tunes

First of all, they are mainly designed to be used in combination with preset slowxx.  
**"f-series"** is for speed up the encoding, with more f the more speed oriented trade-offs are made.  
**"e-series"** (full form: ENHANCE!) is for slow down the encoding speed. As you might have guessed from its sarcastic name, it's not necessarily a good choice as its purpose is purely the reduction of encoding speed and the induction of agony and suffering.  
**"vq-series"** is for quality. The letter v stands for the vmaf as the assistant, it conveniently also stands for my personal visual comparison is involved. It's main goal isn't very speed relavent but it also slows down the encoding speed, so I have split them into 3 levels.  