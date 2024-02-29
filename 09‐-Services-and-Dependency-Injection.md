# create email service in app folder:
`$ng g s email`

# Service using Dependency Injection:

![3- Service using Dependency Injection](https://github.com/durmax/AngularTutorial/assets/66137962/f3167a06-d442-41c5-882c-6c11a3d9df8d)

# The Hierarchical Injector:

![image](https://github.com/durmax/AngularTutorial/assets/66137962/3e0bfe88-66cd-44e6-a057-1a9e5e4f0476)


## To get an instance of AccountService from upper component, simply do **not** call it in **providers**:
![image](https://github.com/durmax/AngularTutorial/assets/66137962/370ab159-5b17-49d8-931e-1adf4e903eaf)


## Inject Service in app.module.ts (highest level), all components use the same instance.
![image](https://github.com/durmax/AngularTutorial/assets/66137962/e88e7125-4973-4cb3-a2e0-13e51f7bcd07)

## Inject Service in other service:
![image](https://github.com/durmax/AngularTutorial/assets/66137962/66fb75b1-44a2-496e-ada5-872043ec4d90)

# [Component Interaction with Services](https://www.youtube.com/watch?v=dcoiUJrdsP0&list=PL1BztTYDF-QNrtkvjkT6Wjc8es7QB4Gty&index=51&pp=iAQB):
using event
![Component Interaction with Services](https://github.com/durmax/AngularTutorial/assets/66137962/2416c1ac-d5e8-4aea-8df2-e40384cb1ceb)


