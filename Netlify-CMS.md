*Jekflix Template 2.0* is ready for Netlify CMS integration, which means you can create/edit posts, authors, categories, theme, etc... without touching a line of code!

# Deploy with Netlify

Use the Netlify [documentation](https://www.netlify.com/docs/continuous-deployment/) to set up *Continuous Deployment*.

When setting the **Build command**, change it to `gulp build`. If you deployed your site already and forgot to do that, follow the steps below:

1. Go to the top menu and select **Deploys**
1. In **Continuous Deployment > Build Settings**, click on **Edit settings**
1. Change the **Build command** to `gulp build`

That's it. Every time you push a new commit, your project will build and deploy.

# Integrate with Netlify CMS

(explain here about Identity)