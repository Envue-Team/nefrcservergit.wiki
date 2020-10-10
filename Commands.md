## Commands for deployment
``npm run build`` for building the code to a production build

``aws s3 sync ./dist s3://nefrc-virgina-bucket`` pushes the dist folder to the S3 bucket.
