---
layout: plain
---

<p align="center">
  <img src="/images/quickcounts.png" width="300px"/>
</p>


## About

On July 1, 2018, over 3000 government representatives were elected at the polls
in one of the biggest general elections in Mexican history.
The Mexican electoral authority (INE in Spanish) organized a system of
quick counts to predict the results of the Presidential election,
along with some governorship elections.
Nine statisticians were invited to form the so-called quick counts committee.



A quick count is a statistical method to estimate the results of an election
the day it takes place.
However, unlike an exit poll, a quick count is based on information
reported directly from polling station officers,
thereby making the data more reliable.


I worked with committee member
[Dr. Manuel Mendoza](https://facultad.itam.mx/en/facultad/15063-manuel-mendoza-ramirez)
as his research assistant for this project, along with
[Gerardo Orantes](https://education.rstudio.com/trainers/people/orantes_jordan+gerardo/).
We devised the sampling design for the state of Chiapas,
and estimated the results for the governorship elections in
Chiapas, Guanajuato, and Morelos.
Most importantly, we also estimated the Presidential election results,
which was done by combining the results from multiple models, ours included.
In fact, I got to print the 
[official election-night statistical projection report](/docs/quick_counts_signed_results.pdf).
This report was signed by the quick counts committee and handed to INE's President, 
who broadcast the results on national television.



I created this webpage to compile the reports, talks, and other content in which
Manuel, Gerardo, and I worked on.
For more Bayesian inference in quick counts,
make sure to check out the work by Teresa Ortiz,
Michelle Anazarut, Luis Felipe González, and Ixchel Meza
[here](https://tereom.netlify.app/talk/2021-foro-ame/).


## Publications


- Mendoza,. M. (2019). Statistics and politics: Quick counts in Mexico.
*Significance, 16*(6), 28&ndash;31. \
<a onclick="setClipboard('
@article{mendoza2019,
  title={Statistics and politics: Quick counts in Mexico},
  author={Manuel Mendoza},
  journal={Significance},
  volume={16},
  number={6},
  pages={28--31},
  year={2019}
}
   ')">
 <i class="fas fa-copy" style="font-size:20px"></i> copy bibtex
</a> &emsp;
<a href="https://rss.onlinelibrary.wiley.com/doi/full/10.1111/j.1740-9713.2019.01338.x">
  <i class="fas fa-external-link-alt" style="font-size:20px"></i> publication
</a>

- **Diluvi, G.C.**, Mendoza, M., and Orantes, G. (2018).
La estadística detrás de los conteos rápidos de 2018.
(Statistics in the 2018 Mexican general election quick counts.)
*Laberintos e Infinitos, 48*(1), 29&ndash;37. \
<a onclick="setClipboard('
  @article{diluvi2018,
    author = {Gian Carlo Diluvi and Manuel Mendoza and Gerardo Orantes},
    title = {La estadística detrás de los conteos rápidos de 2018.},
    journal = {Laberintos e Infinitos},
    volume = {48},
    number = {1},
    pages = {29--37},
    year = {2018}
  }
   ')">
 <i class="fas fa-copy" style="font-size:20px"></i> copy bibtex
</a> &emsp;
<a href="/docs/quick_counts_laberintos.pdf">
  <i class="fas fa-external-link-alt" style="font-size:20px"></i> publication
</a> &emsp;
<a href="https://github.com/GiankDiluvi/Mexico2018Elections_QuickCounts">
  <i class="fab fa-github" style="font-size:20px"></i> code
</a> &emsp;
<a href="https://docs.google.com/presentation/d/1cxCtWRhy2FqJQgSE2inpa8s3rbYSWydorpuJh39T2lk/edit?usp=sharing">
  <i class="fas fa-desktop" style="font-size:20px"></i> slides
</a>


- Mendoza, M., **Diluvi, G.C.** and Orantes, G. (2018).
 Descripción del método de estimación Bayesiano y Estratificación
 y tamaño de muestra para Chiapas.
(Description of the Bayesian estimation model and Stratification and
sample size for Chiapas.)
In Criterios científicos, logísticos y operativos para la realización
de los Conteos Rápidos y protocolo para la selección de las muestras.
(Scientific, logistic, and operational criteria for the Quick Counts and
sampling design protocol),
pp. 43&ndash;45 and 53&ndash;67. \
(Technical report explaining the estimation methods and sampling designs
used by the quick counts committee, developed for the
government but publicly available.) \
<a onclick="setClipboard('
  @incollection{mendoza2018,
    author = {Manuel Mendoza and Gian Carlo Diluvi and Gerardo Orantes},
    title = {Descripción del método de estimación Bayesiano y Estratificación
    y tamaño de muestra para Chiapas},
    booktitle = {Criterios científicos, logísticos y operativos para la realización
    de los Conteos Rápidos y protocolo para la selección de las muestras},
    publisher = {Insituto Nacional Electoral},
    pages = {43--45, 53--67},
    year = {2018}
  }
   ')">
 <i class="fas fa-copy" style="font-size:20px"></i> copy bibtex
</a> &emsp;
<a href="https://repositoriodocumental.ine.mx/xmlui/bitstream/handle/123456789/96237/CGor201805-28-ap-27-a1.pdf">
  <i class="fas fa-external-link-alt" style="font-size:20px"></i> publication
</a>




## Dashboard


I developed a dashboard (in Spanish) on Shiny apps that compiles the evolution
of the estimations of all the members of the quick counts committee for the
Presidential election.
For our team, I also included biplots of the posterior distribution of the estimates.



<a href="https://giankdiluvi.shinyapps.io/quickcountmx_dashboard/" >
  <i class="fas fa-chart-bar" style="font-size:20px"></i> dashboard
</a> &emsp;
<a href="https://github.com/GiankDiluvi/quickcountmx_dashboard" >
  <i class="fab fa-github" style="font-size:24px"></i> code
</a>


<p align="center">
  <img src="/images/quickcount_dashboard_logo.png" width="800px"/>
</p>
