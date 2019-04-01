DeepSqueak 2.0 was designed and tested with MATLAB 2018a and 2018b.

To run DeepSqueak, navigate to the main DeepSqueak folder in MATLAB, and
type "DeepSqueak" into the command line.

DeepSqueak will add itself to the MATLAB path after running.

# Table of Contents:
* [<span class="underline">Installation</span>](Installation)
* [<span class="underline">Main Window</span>](main-window)
* [<span class="underline">USV Detection</span>](usv-detection)
    * [<span class="underline">Selecting Audio
Files</span>](selecting-audio-files)
    * [<span class="underline">Output</span>](output)
    * [<span class="underline">Training Detection
Networks</span>](training-detection-networks)
* [<span class="underline">Selection Review</span>](selection-review)
    * [<span class="underline">Keyboard Shortcuts</span>](keyboard-shortcuts)
    * [<span class="underline">Contour Detection</span>](contour-detection)
    * [<span class="underline">Post Hoc Denoising</span>](post-hoc-denoising)
* [<span class="underline">Call
Classification</span>](call-classification)
    * [<span class="underline">Unsupervised
Clustering</span>](unsupervised-clustering)
    * [<span class="underline">Supervised
Classification</span>](supervised-classification)
    * [<span class="underline">Syntax Analysis</span>](syntax-analysis)
* [<span class="underline">Other Tools</span>](other-tools)
* [<span class="underline">Import & Export</span>](import-export)
    * [<span class="underline">Export to Excel</span>](export-to-excel)

```
                                   +-----------------+
                            v-----<| Export to Raven |<--------<
                            |      +-----------------+         |
                            v                                  |
              +-------------+---+                              |
       >----->| Raven Table     |>---v                         |
       |      +-----------------+    |                         |
       |                             |                         |
       |      +-----------------+    |                         |         +-----------------------------+   
       >----->| MUPET Output    |>---v                         |         | Syntax Analysis             |   
       |      +-----------------+    |   +--------------+      |         +-----------------------------+   
       |                             >-->| Import Calls |>--v  |         | Transition probabilities    |   
       |      +-----------------+    |   +--------------+   |  |   >-----| between call classification |<------<
       >----->| Ultravox Output |>---^                      |  |   |     |                             |       |  
       |      +-----------------+    |                      |  |   |     +-----------------------------+       |  
       |                             |                      |  |   |                                           |  
       |      +-----------------+    |                      |  |   |                                           |  
       >----->| XBAT Output     |>---^                      |  |   |                                           |  
       |      +-----------------+                           |  |   |                                           |  
       |                                                    |  |   |                                           |  
       |                                                    |  |   |                                           |  
       ^                                                    v  ^   ^                                           ^   
+------+------+                              +--------------+--+---+--+                               +--------+--------+     
| Audio Files |     +----------------+       | Detected Call Files    |                               |   Excel Table   |     
+-------------+     | "Detect Calls  |       +------------------------+      +-----------------+      +-----------------+     
|   *.wmf     +>---------------------------->| *.m file containing    +>---->| Export to Excel |>---->| Call Statistics |
|   *.wav     |     | "Multi Detect" |       | Audio and call box     |      +-----------------+      |                 |     
|   *.flac    |     +----------------+       |                        |                               |                 |     
|   *.UVD     |                              |                        |                               |                 |     
+-------------+                              +-+-+---------+-----+----+                               +-----------------+     
                                               ^ v         ^     v
                                               | |         |     |
                                               | |         |     |
                                               | |         |     |
                                               ^ v         |  +--+-----------------+        +-------------+
                            +------------------+-+-+       |  | Contour Extraction |>------>| t-SNE Plot  |
                            | Call Refinement      |       |  +--+-----------------+        +-------------+
                            +----------------------+       |     |
                            | Manual Review        |       |     |
                            | Post-hoc Denoising   |       ^     v
                            | Threshold Adjustment |     +-+-----+-------------------+
                            +----------------------+     | Call Classification       |
                                                         +---------------------------+
                                                         | K+means Clustering        |
                                                         | Supervised Classification |
                                                         |                           |
                                                         +---------------------------+

```