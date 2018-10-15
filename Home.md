## 1. Context 

Many analogue and digital tuners are available for musical instruments, and some of the implementations and real time implications were studied for this project. The notable development was with the Autotune system in the 1990s, which made real time pitch correction available via a software plugin. Their patent application from 1997 describes the outline of the system. Recent developments have included a hardware implementation, which is shown at http://www.autotuneforguitar.com. 

To get this kind of system to sound natural with a fretless instrument will be a real challenge, as vibrato and slides will be difficult to keep in tune (or even define what is correct), but the intention is to provide a proof of concept that could be developed to be more musical tool. 
No current application is available for bass instruments. Also, a novel development to the existing technology is described and was implemented, in order to allow the effect to be applied in real time. 

## 2. Basic design and setup 

The choice of targeting a single instrument was made to restrict the potential complications that could arise from attempting a universal system. The instrument type chosen is all of the following: mono; monophonic (ignoring the possibility of double-stops); and within a certain frequency range. Also, the percussive nature of the instruments mean that the notes that they produce have a characteristic and predictable envelope, whilst the uninterrupted fingerboard (that is, by frets) gives rich possibilities for both erroneous performance and the hope of improvement by the proposed system. 

A simple user interface was developed, allowing the user to set the retune speed and threshold, as well as showing the current pitch class and the current deviation from that pitch centre. Figure 1 shows the GUI. Further work could give an indication of when and how the autotune is operating. 
The system operates on a buffer basis, where on completion of a buffer of input samples, the buffer is used to identify the current pitch, then the required pitch shift is calculated, then the pitch shift applied and the new values passed to an output buffer. 

<p align="center">
<b>Figure 1: The project GUI.</b>
</p>

<p align="center">
<img width="500" src="https://github.com/dave-foster/bass-autotune/blob/master/Images/GUI.png">
</p>

## 3. Pitch detection

The first step required for the implementation is to identify the exact pitch of the currently playing note from the windowed audio buffer. Various techniques for pitch detection are available to the DSP programmer, both in the time and frequency domain. To choose the best one for this project, the following criteria were used: it needs to be highly accurate, ideally to within a cent (semitone/100) of the actual pitch; it needs to operate with the smallest possible buffer size, to reduce system latency for both the visual feedback and in correcting the pitch; octave errors are not important, as long as the correct note “name” and proximity are identified. The problem with getting the pitches of the lower notes of the chosen instruments is that, by definition, they need larger windows to fully describe the oscillation of the waveform. Given that the lowest string of the (regular) double bass is E1 = 41.2Hz, to capture the specific tuning of this note at a sample rate of 44100 would require the window size to be at least 2141 samples long. If a window of 4096 samples was used, this would equate to approximately a 0.1 second delay in delivering the results, which may be acceptable with the display but would cause a noticeable delay in the pitch correction.
The YIN algorithm (first proposed by A. de Cheveign and H. Kawahara) was chosen and implemented as a separate class. YIN is a refinement of auto-correlation, where the square difference of the signal is normalised to give a estimation of the fundamental frequency. The accurate frequency is then obtained using quadratic interpolation. An advantage to using this approach is that it also give a confidence rating for the pitch estimate, which was used in the code to decide whether or not to trust the output of the algorithm, and so to avoid some erroneous results.

## 4. Correcting pitch

The pitch detection stage identifies the target and actual pitch, and both the difference and the ratio between them. To produce the most natural results, and avoid audio artefacts, the pitch should ideally not switch straight to the target pitch, instead blending into the original somehow. The problem with using the larger analysis window required for identifying the low notes is that it introduces considerable and noticeable latency into the system, meaning that it cannot be used in real time. A novel approach was developed and implemented, namely having the original (untuned) signal running concurrently with the tuned (but delayed) signal, and to cross-fade between them at such a point that the note seems as one. The fact that the tuned signal is delayed should not be noticed as it is going to be in the steady state portion of the note, and will be cycling similar to the original.

When a new pitch above the amplitude threshold is identified, the system pauses for a duration determined by the user defined speed setting, after which the original signal cross-fades into the tuned signal. The amplitude threshold was used again to determine when to cross-fade back: when the note envelope decreases below the threshold, the original signal is cross-faded back in. The system is shown graphically in figure 2. Getting the signals to balance proved to be challenging (and was not entirely solved), as the amplitude of the two signals does not match, as the delayed signal will be at a higher level than the original. An attempt to rectify this was made by comparing the previous window for both maximum value and RMS value, then attenuating the tuned signal by the difference.

<p align="center">
<b>Figure 2: A flow diagram of the cross-fading for real time implementation.</b>
</p>

<p align="center">
<img width="1000" src="https://github.com/dave-foster/bass-autotune/blob/master/Images/Flow_Diagram.png">
</p>

The usual Autotune operation of sliding up to the correct note over the duration of the user set ”speed” parameter was implemented, but caused audio artefacts so was taken out. The code is left commented out in the submission.

To apply the required pitch shift, I decided to overlook the standard phase vocoder implementation: partly for the challenge (as the phase vocoder code is included in the course text), and partly in order to aid computational complexity by remaining entirely in the time domain. The method used is described in Lent (1989), and involved shifting cycles of the original sound and overlap - adding at shifted intervals. The previously identified pitch is used to calculate the length of a cycle, and this is exploited to create a quasi-periodic signal at the altered pitch. Cycles have to be added or skipped whenever one buffer gets too far ahead of the other.

## 5. Results

The system was tested using recordings of a fretless bass guitar, and the results shown in Figure 3 and 4. The graphs on the left show the waveform and pitch of the original, and on the right the waveform and pitch of the processed sound. Figure 3 is a G2 (open G string, MIDI pitch 43) and Figure 4 a G1 (3rd fret on the E string, MIDI pitch 31). Listening to the recordings, there is still a noticeable sound artefact at the first cross-fade point. Apart from that, the graphs show that the system works effectively as designed, and that the pitches (which are both somewhat flat) are corrected for the duration set in the user interface.

<p align="center">
<b>Figure 3: MIDI Pitch 43, before (left) and after (right) application of the effect.</b>
</p>

<p align="center">
<img width="1000" src="https://github.com/dave-foster/bass-autotune/blob/master/Images/Fretless_G2_Before_and_After.png">
</p>

<p align="center">
<b>Figure 4: MIDI Pitch 31, before (left) and after (right) application of the effect.</b>
</p>

<p align="center">
<img width="1000" src="https://github.com/dave-foster/bass-autotune/blob/master/Images/Fretless_G1_Before_and_After.png">
</p>

## 6. Future development

The cross-fading technique needs to be improved to make it seamless in every scenario, and assuming that the output is rather un-musical (given that it outputs a pure, un-wavering tone, albeit with amplitude modulation), further development could include allowing vibrato and slides.

A possibility that was consciously overlooked during development, because it seems extremely unlikely to occur, was that a note could be played exactly equidistant from 2 adjacent semitones: i.e. 50 cents sharp or flat. If that note then oscillated at all in pitch, then the outputted correct pitch would oscillate between the two pitches and sound very artificial. A hysteresis threshold could be set up so that, once a pitch has deviated into the realm of one semitone, it has to wander further to another for it to be identified as such.

Getting the system to accurately process double-stop, i.e. a polyphonic system, would require a different class of pitch identification and alteration approach.

## 7. References
Antares Audio Technologies LLC (1997). Pitch detection and intonation correction apparatus and method. US5973252A.

Reiss, J. and McPherson, A. (2015). Audio effects. 1st ed. Boca Raton, Fla. [u.a.]: CRC Press, Taylor & Francis Group.

Lent, K. (1989). An Efficient Method for Pitch Shifting Digitally Sampled Sounds. Computer Music Journal, 13(4), p.65.

De Cheveign, A. and Kawahara, H. (2002). YIN, a fundamental frequency estimator for speech and music. The Journal of the Acoustical Society of America, 111(4), pp.1917-1930.

Blogs.zynaptiq.com. (2017). Time Stretching And Pitch Shifting of Audio Signals An Overview — Stephan Bernsee’s Blog. [online] Available at: http://blogs.zynaptiq.com/bernsee/time-pitch-overview/
[Accessed 20 Mar. 2018].