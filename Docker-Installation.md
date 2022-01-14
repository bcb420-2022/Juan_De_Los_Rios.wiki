 ## Objective

1. download and install docker
2. create a new image and container from the bcb420 Dockerfile

Time estimated: 1hr; Time taken: 1hr.  
Date started: 12-01-2022; Date completed: 12-01-2022

 ## Progress

1. Installed docker for Macs with Intel chip from https://www.docker.com/products/docker-desktop
2. Ran command from Terminal:
`docker run -e PASSWORD=changeit --rm \`
  `-v "$(pwd)":/home/rstudio/projects -p 8787:8787 \`
  `risserlin/bcb420-base-image:winter2022`
3. Visited localhost:8787 and created R Markdown file to confirm files are stored in proper directory

 ## Result

1. Docker successfully setup and confirmed to work
2. Created Notebook in bcb420 container

 ## Conclusion

1. Docker allows users to maintain the 'environment' of their code without having to worry about updates to R or required packages introducing unpredictable alterations to code function. 