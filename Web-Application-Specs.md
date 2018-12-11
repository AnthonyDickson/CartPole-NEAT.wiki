In the front end I want to:
* have various plots showing statistics about how the genetic algorithm (GA) is doing (e.g. min, max, and mean fitness)
* Show a stacked plot of the different species so I can watch how species die out/become prolific.
* Display the fittest individual and their neural network (NN) structure.
* Hovering over parts of the stacked plot should display the structure of the species and show other info about the species.
* mainly use Reactjs and Bootstrap for the basic stuff
* use javascript live for live plotting
* update plots periodically  

For the back end of things:
* Have a flask RESTful API to serve as the backend.
* This should run and serve the webapp from a docker container.
* Run data should be saved in MongoDB which is also running from the docker container.
* Support saving run data and possibly be persistent somehow (MongoDB hosting?)
 