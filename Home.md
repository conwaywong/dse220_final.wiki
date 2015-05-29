# Download Beer data

    for y in {1..8}; 
      do mkdir Year$y; 
      cd Year$y; 
      s3cmd get --recursive s3://dse-iri-dataset/Year$y/External/beer/; 
    cd ..; 
    done
