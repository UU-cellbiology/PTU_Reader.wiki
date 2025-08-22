> **TL;DR:** Fast lifetime is a _fast_ way to estimate average lifetime per pixel without fitting,   
> but taking into account the IRF (instrument response function).  
> It is basically a "honest" average lifetime of photons per pixel, minus IRF(t=0) estimate.   
> IRF(t=0) is estimated differently in different software (by this plugin, SymPhoTime, Leica, Zeiss),  
> therefore fast lifetimes can be a little bit different, up to some constant additive factor (usually small).

Usually, the main goal of FLIM is to characterize lifetime decay curves.  
This is best achieved by curve fitting and extracting the relevant parameters.   
However, curve fitting is relatively complex and requires the choice of a model and parameters.   
So at some point (I think) in the PicoQuant SymPhoTime software appeared so-called "fast lifetime"  
as a way to estimate IRF "corrected" average lifetime.  

What is IRF, and why do we need to correct for it?   

IRF stands for Instrument Response Function.   
I will explain it using a specific example.  
So the lifetimes of fluorophores are distributed exponentially.  
For now, let's consider a single, "monoexponential" distribution of a decay.   
If we were to measure photon arrival times in an "ideal world"
and then calculate its average,   
it would be the same as the exponential fitted lifetime (it is a property of the distribution).  

In reality, this would not be the same, 
because we measure it with an instrument, which is not ideal or perfect.   
Our instrument (microscope + counting hardware) has so-called IRF or [instrument response function](https://www.tcspc.com/doku.php/howto:how_to_work_with_the_instrument_response_function_irf).   
Even if the photon arrives immediately, right after the excitation pulse,   
we cannot detect its time as zero. The instrument will detect it with a delay and a bit of a "spread".   
Because of many things (shown below), this "immediate" photon time is gonna look like this:   
<img width="421" height="118" alt="IRF-1" src="https://github.com/user-attachments/assets/8490aa58-6bb0-4d1b-91e8-cc3f1964903c" />
   
This is the IRF that (in principle) can be measured.  
Taking this into account, our "ideal" exponential distribution   
in the process of measurement is also going to change its shape.   

<img width="362" height="370" alt="conv-1" src="https://github.com/user-attachments/assets/ed69b34d-7393-4e76-8ea1-e7f861b27dd4" />

 






 

