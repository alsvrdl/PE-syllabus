---
title: Chapter 2 - Signal processing
numbering:
  headings: true
  enumerator: 2.%s
  exercise:
    enumerator: set E.%s
---
In physical experiments, we measure signals for a certain amount of time after which the signal is cut off, this is called windowing. Moreover, the measuring of physical phenomena takes place at discrete time intervals through sampling. This is necessary when the measurements have to be digitized before they can be processed by a computer.

However, sampling and windowing will cause artifacts in the information contained within the signal. For instance, sampling causes high-frequency changes between two sample points to not be recorded. Before we explore artifacts further in Section {ref}`sectie:artefacten` we introduce a powerful mathematical tool that will simplify the interpretation of the processes that cause these artifacts, namely convolution.

# Convolution

We have already encountered the convolution operator in Section {ref}`sec:impulsestep`, where we also already saw hints of an important connection between this convolution operator and the Fourier Transform. Here we will formalize that relation.

- **Convolution:** Let $u(x)$ and $v(x)$ be two functions. The convolution of $u(x)$ and $v(x)$, $y(x)$, is defined as:


  $$
  y(x)=\int_{-\infty}^\infty u(s) v(x-s) \mathrm{d}s \overset{\text{def}}{=} u(x) \otimes v(x) 
  $$ (eq:Convolutie)
  
  The convolution operation is commutative, $u \otimes v = v \otimes u$,distributive,
  $u \otimes (v_1 + v_2)=u \otimes v_1 + u \otimes v_2,$ and associative,
  $u \otimes (v \otimes w)=(u \otimes v)\otimes w.$
- **Convolution theorem:** The Fourier Transform $Y(\omega)$ of the product of two signals $x_1(t)$ and $x_2(t)$ is equal to the convolution of their individual Fourier Transforms:
  
  ```{math}
  :label: eq-convolutieT
  \begin{aligned}
  y(t)&=x_1(t)x_2(t),\\
  Y(\omega)&=\frac{1}{2\pi}X_1(\omega)\otimes X_2(\omega).
  \end{aligned}
  ```
  
  Note that the factor $1/2\pi$ depends on the definition (Equation {ref}`eq-FT`) of the Fourier Transform. We have a similar relationship for the reverse case: the convolution of functions in the time domain is given by the Fourier Transform of the product of the Fourier Transforms of the individual functions:
  
- **Proof of the convolution theorem:** Using the Fourier Transform (Equation {ref}`eq-FT`):

  ```{math}
  :label: eq-conv-proof
  
  \begin{aligned}
  Y(\omega)
  &=\frac{1}{2\pi}X_1(\omega) \otimes X_2(\omega)\\
  &=\frac{1}{2\pi}\int_{-\infty}^\infty X_1(s)X_2(\omega-s)\,\mathrm{d}s\\
  &=\frac{1}{2\pi}\int_{-\infty}^\infty
  \left(\int_{-\infty}^\infty x_1(t)e^{-ist}\,\mathrm{d}t\right)
  \left(\int_{-\infty}^\infty x_2(\tilde{t})e^{-i(\omega-s)\tilde{t}}\,\mathrm{d}\tilde{t}\right)
  \,\mathrm{d}s\\
  &=\frac{1}{2\pi}\int_{-\infty}^\infty\int_{-\infty}^\infty
  x_1(t)x_2(\tilde{t})e^{-i\omega\tilde{t}}
  \left(\int_{-\infty}^\infty e^{-is(t-\tilde{t})}\,\mathrm{d}s\right)
  \,\mathrm{d}t\,\mathrm{d}\tilde{t}\\
  &=\int_{-\infty}^\infty\int_{-\infty}^\infty
  x_1(t)x_2(\tilde{t})e^{-i\omega\tilde{t}}
  \delta(t-\tilde{t})
  \,\mathrm{d}t\,\mathrm{d}\tilde{t}\\
  &=\int_{-\infty}^\infty
  x_1(t)x_2(t)e^{-i\omega t}
  \,\mathrm{d}t.
  \end{aligned}
  ```
  
  And we do indeed see that this is the Fourier Transform of
  $y(t)=x_1(t)x_2(t)$.[^reference]
  The proof of the reverse case is obtained in a similar fashion.

An important example of the convolution theorem is the relation between input and output signals. In the time domain this relation is given by {eq}`eq-impulseconv`, with $h(t)$ the impulse response function:

$$
\begin{aligned}
y(t) &= h(t)\otimes x(t) \,,
\end{aligned}
$$

while in the frequency domain it is given by {eq}`eq-y`, with $H(\omega)$ the transfer function and Fourier transform of $h(t)$:

$$
\begin{aligned}
Y(\omega) &= H(\omega)X(\omega) \,.
\end{aligned}
$$

The convolution of two signals is generally not very easy to visualize. In Karu's book {cite}`Kar02` there is an explanation of how, by moving and mirroring the signals, you can determine the overlap of the signals and by extension the convolution. We will, however, not look into this any further. There is, however, one simple convolution that we will use: the convolution of a signal with the delta function, or with a row of delta functions (think of a comb-like signal).

We will use convolution with delta functions in both the time and frequency domains, as shown in {numref}`fig-Modulatie`, {numref}`fig-Convolutie1`, and {numref}`fig-Convolutie2`. Why convolution with a delta function is so important will be shown in the first example. In the second example we show how convolution can be used to explain how an AM radio signal is modulated.

## Example convolution 1: Product of cosines

To make direct use of the previous proof, we consider the product of two cosines with frequencies $\omega_1$ and $\omega_2$:

$$
\begin{aligned}
x_1(t) &= \cos(\omega_1 t) \,,\\
x_2(t) &= \cos(\omega_2 t) \,,\\
y(t) = x_1(t)x_2(t)
&= \cos(\omega_1 t)\cos(\omega_2 t)\\
&= \frac{\cos((\omega_1+\omega_2)t)+\cos((\omega_1-\omega_2)t)}{2} \,.
\end{aligned}
$$

The Fourier transform of $y(t)$ is given by two delta functions per cosine term:[^cos-ft]

$$
\begin{aligned}
Y(\omega)=\frac{\pi}{2}\Bigl(
\delta(\omega+\omega_1+\omega_2)
+\delta(\omega-\omega_1-\omega_2) \\
+\delta(\omega+\omega_1-\omega_2)
+\delta(\omega-\omega_1+\omega_2)
\Bigr) \,.
\end{aligned}
$$
```{figure} ../figures/H2_Convolutie_cosinus.png
:width: 100%
:name: fig:concos
:label: fig:concos

On the left we have the Fourier Transform of the product of two cosines. We can use convolution to quickly determine the Fourier Transform of the product of two signals.
```
We can see the result in {numref}`fig:concos`. Now we would like to see if this result could have been obtained using convolution:

$$
\begin{aligned}
Y(\omega)
&=\frac{1}{2\pi} X_1(\omega) \otimes X_2(\omega)\\
&=\frac{1}{2\pi}\int_{-\infty}^\infty X_1(\tilde{\omega}) X_2(\omega-\tilde{\omega}) \,\mathrm{d}\tilde{\omega}\\
&=\frac{\pi}{2}\int_{-\infty}^\infty
\left(\delta(\tilde{\omega}+\omega_1)+\delta(\tilde{\omega}-\omega_1)\right)
\left(\delta(\omega-\tilde{\omega}-\omega_2)+\delta(\omega-\tilde{\omega}+\omega_1)\right)
\,\mathrm{d}\tilde{\omega}\,.
\end{aligned}
$$

Now use the fact that when integrating the product of two delta functions you can substitute the value of $\tilde{\omega}$ that makes the argument of the second delta function $0$ into the first delta function:

$$
\int_{-\infty}^\infty
\delta(\tilde{\omega}+\omega_1)\delta(\omega-\tilde{\omega}-\omega_2)\,
\mathrm{d}\tilde{\omega}
=
\delta(\omega+\omega_1-\omega_2)\,.
$$

When we use this, we obtain

$$
\begin{aligned}
Y(\omega)
=
\frac{\pi}{2}\Bigl(
&\delta(\omega+\omega_1+\omega_2)
+\delta(\omega-\omega_1-\omega_2) \\
&+\delta(\omega+\omega_1-\omega_2)
+\delta(\omega-\omega_1+\omega_2)
\Bigr)\,.
\end{aligned}
$$

We see that this is indeed equal to Equation {eq}`eq:Ycos`. This example for the cosines extends to other convolutions with delta functions, as we shall see in the next example.

(sectie:Modulatie)=
## Example convolution 2: Modulation of radio signals

- **Question:** Explain what the frequency spectrum looks like after amplitude modulation with a signal of $100\,\mathrm{kHz}$ is applied to a radio signal with a bandwidth of $5\,\mathrm{kHz}$ by using the convolution theorem.

- **Answer:** Amplitude modulation (AM) is a simple form of modulation wherein an original data signal $x(t)$ is multiplied by a carrier signal, a cosine with frequency $f_d$ (angular frequency $\omega_d = 2\pi f_d$) and amplitude $A$, to create a new signal $u(t)$. Multiplication in the time domain corresponds to convolution in the frequency domain. A single cosine with frequency $f$ consists of two delta functions at $-f$ and $f$ in the frequency domain. This gives

$$
\begin{aligned}
u(t) &= x(t)\,A\cos(\omega_d t)\,, \\
U(\omega) &= \frac{1}{2\pi}X(\omega)\otimes
A\left[\pi\left(\delta(\omega-\omega_d)+\delta(\omega+\omega_d)\right)\right]\, .
\end{aligned}
$$

For $f_d = 100\,\mathrm{kHz}$ and $X(\omega)$ only having non-zero values between $-5\,\mathrm{kHz}$ and $5\,\mathrm{kHz}$, the result is shown in {ref}`fig:Modulatie`.

By using a different carrier-wave frequency for every radio station, multiple radio stations can be received simultaneously because they are distinguishable from one another in the frequency domain. The difference between the highest and lowest absolute value of the signal frequency is called the bandwidth.

```{figure} ../figures/H2_modulatie.png
:width: 100%
:name: fig:Modulatie
:label: fig:Modulatie

Example of how modulation of a (radio) signal can be understood using convolution. Above is the direct multiplication of the signal with a rapidly oscillating cosine. Below is the absolute value of the convolution of the Fourier transforms of both signals. The amplitude spectrum of the Fourier transform of a real signal is symmetric. We see that the frequency spectrum of the signal is shifted in the frequency domain. This modulation is used to allow multiple radio stations to be transmitted without interference occurring; low-frequency signals can only be received efficiently with large antennas.
```

Amplitude modulation has a number of advantages and disadvantages compared to other modulation techniques such as frequency modulation (FM). In FM, the frequency of the carrier wave is modulated instead of the amplitude as in AM. One disadvantage of AM is that it is very sensitive to interference. An advantage is that multiple signals can be listened to simultaneously, whereas doing this with FM would result in a whistling tone. Furthermore, FM requires a larger bandwidth, meaning fewer signals fit within a given frequency range. 

To familiarise yourself with convolution you can do the following exercise set:

```{exercise} exercise set
:label: my-exercise
:class: dropdown
:enumerator: 

- **Question:** Explain what the frequency spectrum looks like after amplitude modulation with a signal of $100\,\mathrm{kHz}$ is applied to a radio signal with a bandwidth of $5\,\mathrm{kHz}$ by using the convolution theorem.

- **Answer:** Amplitude modulation (AM) is a simple form of modulation wherein an original data signal $x(t)$ is multiplied by a carrier signal, a cosine with frequency $f_d$ (angular frequency $\omega_d = 2\pi f_d$) and amplitude $A$, to create a new signal $u(t)$. Multiplication in the time domain corresponds to convolution in the frequency domain. A single cosine with frequency $f$ consists of two delta functions at $-f$ and $f$ in the frequency domain. This gives

$$
\begin{aligned}
u(t) &= x(t)\,A\cos(\omega_d t)\,, \\
U(\omega) &= \frac{1}{2\pi}X(\omega)\otimes
A\left[\pi\left(\delta(\omega-\omega_d)+\delta(\omega+\omega_d)\right)\right]\, .
\end{aligned}
$$

For $f_d = 100\,\mathrm{kHz}$ and $X(\omega)$ only having non-zero values between $-5\,\mathrm{kHz}$ and $5\,\mathrm{kHz}$, the result is shown in {ref}`fig:Modulatie`.

By using a different carrier-wave frequency for every radio station, multiple radio stations can be received simultaneously because they are distinguishable from one another in the frequency domain. The difference between the highest and lowest absolute value of the signal frequency is called the bandwidth.

```{figure} ../figures/H2_modulatie.png
:width: 100%
:name: fig:Modulatie
:label: fig:Modulatie

Example of how modulation of a (radio) signal can be understood using convolution. Above is the direct multiplication of the signal with a rapidly oscillating cosine. Below is the absolute value of the convolution of the Fourier transforms of both signals. The amplitude spectrum of the Fourier transform of a real signal is symmetric. We see that the frequency spectrum of the signal is shifted in the frequency domain. This modulation is used to allow multiple radio stations to be transmitted without interference occurring; low-frequency signals can only be received efficiently with large antennas.
```
```{solution} exercise set
:class: dropdown
the solutions
```
**Wikipedia:** <http://en.wikipedia.org/wiki/Convolution>

(Chapter:FourierTransforms)=
# Fourier Transforms

> *The Fourier Transformation is a method to display information in a different way in order to gain a physical insight and facilitate calculations. Hence, it is important to obtain an intuition for the frequency domain.*

A Fourier Transform is a method to display a signal in a different way in order to gain a deeper physical or mathematical insight. The reason that the Fourier Transform is so successful at this can be understood from Chapter {ref}`Chapter:Elektrisch`, where we saw that the complex exponentials are eigenfunctions of many electrical systems. As a result, the system can be fully characterized by the transfer function $H(\omega)$.

Sampling of a signal in order to manipulate it on a computer makes the signal discrete. It also makes the signal finite because you measure for a certain time period $T$. In this chapter we will examine what effect these two properties have on signal processing by looking at, among others, their effect on the Fourier Transform.

The Fourier Transform (FT) that we came across in Chapter {ref}`Chapter:Elektrisch` represents the most general form of a Fourier transformation. Nevertheless, the four different forms of a signal; discrete or continuous, periodic or non-periodic, all have their own specific Fourier transform. For example, with discrete signals we only have to use the finite number of points for a transformation rather than treating each point like a delta function within a continuous Fourier Transform.

The four Fourier transforms have their own names, and due to their special properties may be defined differently from the standard Fourier Transform that we have seen in Chapter {ref}`Chapter:Elektrisch`. We will see that by making use of the Convolution theorem all the different Fourier transforms may be understood to be special cases of the standard Fourier Transform. In this reader we refer to a Fourier transform (without a capital T) as a general term that encompasses all four different transforms.

```{figure} ../figures/H2_fouriertransforms3.png
:width: 100%
:name: fig-fouriertransforms
:label: fig:fouriertransforms

Overview of the four forms of the Fourier transform. Above the signal is given in the time domain, the modulus of the (complex) Fourier coefficients in the frequency domain are given below.
```

## Overview of the Fourier transforms

Figure {ref}`fig:fouriertransforms` gives an overview of the four Fourier transforms. We will briefly examine and define each of the transforms.[^ft-definitions]

- **Time interval $\Delta t$:** The amount of time in seconds between two data points of a measurement.
- **Period $T$:** The total length in seconds of the measurement.

[^ft-definitions]: The definitions sometimes differ from other sources in the pre-factors used, pluses and minuses, and whether angular frequency $\omega$ or frequency $f$ is used.

**1: Fourier Transform (FT)**
***x(t) is continuous and aperiodic***

All the information in a signal $x(t)$ is transferred, by means of the Fourier Transform, to a continuous function $X(\omega)$ in the frequency domain:

```{math}
:label: eq-FT2a

X(\omega)= \int_{-\infty}^\infty x(t)e^{-i\omega t}\,\mathrm{d}t
```

```{math}
:label: eq-FT2

x(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}X(\omega)e^{i\omega t}\,\mathrm{d}\omega
```

An important property of all Fourier transforms is that the sum of the square of the function in both domains has to be equal. This is Parseval's theorem:

- **Parseval's theorem:** For the Fourier Transform (Equation {eq}`eq-FT2`) the following applies for every signal $x(t)$:

  ```{math}
  :label: eq-Parseval2

  \int_{-\infty}^{\infty}|x(t)|^2\,\mathrm{d}t
  =
  \frac{1}{2\pi}\int_{-\infty}^{\infty}|X(\omega)|^2\,\mathrm{d}\omega
  =
  \int_{-\infty}^{\infty}|X(f)|^2\,\mathrm{d}f
  ```

- **Proof of Parseval's theorem:** We use the expression for the inverse Fourier Transform and the expression for a delta function as used earlier to prove Equation {eq}`eq:Convolutie`:

  ```{math}
  \begin{aligned}
  \frac{1}{2\pi}\int_{-\infty}^{\infty}|X(\omega)|^2\,\mathrm{d}\omega
  &=
  \frac{1}{2\pi}
  \int_{-\infty}^{\infty}\mathrm{d}t
  \int_{-\infty}^{\infty}\mathrm{d}\tilde{t}
  \int_{-\infty}^{\infty}
  x^*(t)x(\tilde{t})
  e^{i\omega(t-\tilde{t})}
  \,\mathrm{d}\omega \\
  &=
  \int_{-\infty}^{\infty}
  x^*(t)\,\mathrm{d}t
  \int_{-\infty}^{\infty}
  x(\tilde{t})
  \delta(t-\tilde{t})
  \,\mathrm{d}\tilde{t} \\
  &=
  \int_{-\infty}^{\infty}
  |x(t)|^2
  \,\mathrm{d}t.
  \end{aligned}
  ```

This theorem is useful when calculating the contribution of noise to your signal by only looking at the frequency spectrum of the noise. This theorem will mainly be used in Chapter {ref}`Chap:Ruis`.

[**Wikipedia article on Fourier Transform**](http://en.wikipedia.org/wiki/Fourier_transform)

**2: Fourier Series (FS)**

***$x(t)$ is continuous and periodic/finite`***

When a signal is periodic we see that the Fourier Transform of the signal only has non-zero Fourier coefficient at discrete values of $\omega_k=k\cdot\frac{2\pi}{T}$, with $T$ the period of the signal. We can understand this by using the convolution from the previous section, see {ref}`fig:Convolutie1`.

The Fourier Series $X[k]$, with $k$ an integer, of a periodic signal $x(t)$ with period $T$ is given by:

:::{math}
:label: eq:FS

\begin{aligned}
X[k] &= \frac{1}{T} \int_0^T x(t)e^{\frac{-i2\pi kt}{T}}\,\mathrm{d}t \,,\\
x(t) &= \sum_{k=-\infty}^{\infty} X[k]e^{\frac{i2\pi kt}{T}} \,.
\end{aligned}
:::

```{figure} ../figures/H2_Convolutie_FS.png
:width: 100%
:name: fig:Convolutie1
:label: fig:Convolutie1

The Fourier Series can be explained using the Fourier Transform and convolution. Above you can see how a periodic signal can be constructed by the convolution of a single period with a series of delta functions. The Fourier Transform is equal to the direct product of the individual Fourier transforms. We see that the frequency resolution is equal to $1/T$.
```

We only have to consider the information of a single period when transforming the signal. This means that also a signal that has only been measured for a certain period $T$ can be transformed to the Fourier domain using a Fourier Series. However, upon performing the inverse Fourier Series it becomes clear that the signal, which was previously only defined between $t=0$ and $t=T$, is made continuous by repeating the signal over its measured period.

Still, a computer works with not only a discrete frequency spectrum but also with discretised time. The Fourier transforms for these signals will be covered in the next two sections where we look at the Discrete Fourier Transform and the Discrete Time Fourier Transform.

[**Wikipedia article on Fourier Series**](http://en.wikipedia.org/wiki/Fourier_series)


**3: Discrete Time Fourier Transform (DTFT)**

***$x(t)$ is discrete and aperiodic***

Suppose we make a discrete set of measurements with a time interval $\Delta t$ between subsequent data points. Instead of a continuous signal $x(t)$ we are now dealing with a sampled signal $x_n=x[n\Delta t]$, a list of numbers wherein each number belongs to a specific discrete value of time $n\Delta t$. The DTFT is given by:

:::{math}
\begin{aligned}
X(\tilde{\omega}) &= \sum_{n=-\infty}^{\infty} x_n e^{-i\tilde{\omega}n} \,,\\
x_n &= \frac{1}{2\pi}\int_{-\pi}^{\pi} X(\tilde{\omega})e^{i\tilde{\omega}n}\,\mathrm{d}\tilde{\omega} \,.
\end{aligned}
:::

Where $\tilde{\omega}=\omega\Delta t$ is the normalized (dimensionless) angular frequency with $\omega$ the physical frequency.

[^cos-ft]: The Fourier transform of $\cos(\omega_0 t)$ is $\pi\left(\delta(\omega+\omega_0)+\delta(\omega-\omega_0)\right)$.
[^reference]: In the second-to-last line of the derivation we have used
$\frac{1}{2\pi}\int_{-\infty}^{\infty} e^{ix(a-b)}\,\mathrm{d}x
=\delta(a-b)$.
