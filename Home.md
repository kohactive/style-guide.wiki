# kohactive Development Guidelines

## git/GitHub
* To get started on a project, fork it to your account.
* Always branch and prefix with `feature_`, `bug_`, `refactor_`, or `release_`
* Submit PRs from your fork to the main repo on the kohactive account.
* Each PR should be reviewed & approved by _at least_ 1 other team member.

## Documentation
* There's no such thing as too much documentation.
* Use the wiki on the GitHub repo for documenting components and other in-depth app intricacies.
* Generated README's are fine and usually quite helpful, but make sure to add project specifics and keep it up-to-date.
* Use [draw.io](draw.io) for diagraming app schematics. The file(s) should be saved to the corresponding repo in `/docs`.

## Design
* Use [Google fonts](fonts.google.com) whenever possible
* [Sketch](https://www.sketchapp.com)

## Front-End
* [Manhattan grid](https://github.com/kohactive/manhattan)
* .scss(some older projects may use .sass)
* Ember, Ember Data, Ember CLI <3
* .hbs(some older projects may use [Emblem.js](http://emblemjs.com))
  * If you really dig, you'll find some HAML in older Rails apps
* Static hosting on S3

## Back-End
* Rails
* Heroku
  * Use pipelines with automatic deployment & review apps
* [Common Rails API w/users setup](https://gist.github.com/johnkoht/172ac1cf1123db67974692a48418a642)
* [Sinatra Microservice Project Setup](https://gist.github.com/johnkoht/b481c74498c28e05d63600cdb1c28a56)

## WordPress
* We use [Pantheon](https://pantheon.io) for hosting, and strongly recommend it for our clients to use.
* Projects start from our [sage-but-better repo](https://github.com/kohactive/sage-but-better), which is well-documented.
  * If you find a lapse in the docs, update them and submit a PR.
  * Same goes for any code updates: make the updates and submit a PR for discussion.
