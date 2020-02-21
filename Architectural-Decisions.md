[Original](https://github.com/garageScript/c0d3/wiki/Login---Register-Wiki/_edit)

# Code Quality
* Code Organization
  * [How Stories should be organized](https://github.com/garageScript/c0d3-app/pull/40#pullrequestreview-362340462)

# c0d3.com Scale / High Availability
To understand how to scale, we decided to focus on the following components:
* c0d3.com - main site for users to learn, study, review submissions.
* chat.c0d3.com - chat site for users to ask for help and chat with other users (users will spend majority of their time here)
* git.c0d3.com - repository management for user's projects. Will use for central authentication systems.

## Problems to address
* In v1 of c0d3.com, there are 3 accounts create for each user (chat, gitlab, and c0d3.com). This created a problem where users end up with different username / password across chat, gitlab, and c0d3.com. 
* Scale: We want to scale each component independently of each other because they get different usage.

## Conclusion
* We want 1 central authority for user information. Gitlab currently offers the most robust system. Since this service will receive the lowest traffic, we need 2 instances: One for main production use and another for redundancy.
* c0d3.com will be serverless, so we can use as needed.
* chat.c0d3.com: This is most heavily used by users, getting around 600-1000 messages / day with only 30 active users. We want chat to scale across a kubernetes cluster.

### Demo
* We got a working authentication service (proof of concept, not polished): 
  * [Gitlab](https://gitlab.garagemeal.com)
  * [Chat](https://chat.garagemeal.com)

--- 

# c0d3.com Signup / Login Workflow
[Link to c0d3.com login / register notes](https://www.notion.so/c0d3-com-Signup-Login-Workflow-9c49f29e62314ea2865e81b708c0f734)  
c0d3.com needs a way to interact with users, sign the users for GitLab and MatterMost service, and a way to track their progress through the curriculum.

# Purpose

The purpose of this document is to discuss the flow and layout for Login / SignUp for c0d3.com

# Register

## Inputs

![Register Input](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e25910b9-fb62-4705-888e-56fb77639881/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45KXF5RTCK%2F20200113%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200113T071926Z&X-Amz-Expires=86400&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCeAjBltO%2BjcGllXvIn7AxpkTZF0pMvnMRm14v36AW8EQIhAO%2B0R27OeWCaGkEMjG1scv5WIxjr4iarpLOZ6RBs1wOdKrQDCD0QABoMMjc0NTY3MTQ5MzcwIgxZ%2FYuZycBvSDb8zZIqkQNHL1uXv8p%2Bfh6gUyymRufhBWyRSOnbOHYEhUyatCVQSu4PP5pI%2FBof4bXng9GW9WtpHkczjIvAHaVwcR3xtdY92GxCHtTI7g%2FUvarIeKN94rJ90%2BV6uALnA%2BgAlecf%2BJHsrjKsvA1cXfzXk2J26JOeqL0J60TRK1fzCPIVRlnLe4DE%2BNZZA6zcsBOLKmh23RB5SoceBrXxKuKm9TeXR5oRcK2ixGaQbxcHasWowdo2YQpbSBbtlpglx8FTy5%2BiAKEazXIJkRqkhI7oifLcWxovOg5pV6hHDrKFGkG%2B%2FtlcrFC29bioO%2FpXFAbODIr3mb%2F90av6P405M6xGyymwDz01GTz8sKht7VYIZPNWze2Ch0C4%2FspxCgmj%2FqtB0oYrPsH1Zq66uQlHZfYDlUW8z4KauvEzQzu%2Fpw0LnPgdNjKqbJJJG7WvofGcwzqLQpa4M9ZMifxjktPA9CDII75kuGbZF0gsLowoooGOf3urMU1fnLHzqAzJ8J78%2FPlVwko6uAbWiP9ePmV2%2F%2Bsj4Tgy1akikTDg1%2B%2FwBTrqAbL%2FrlQlajZz%2BZFR7ZCjA5j2va5sLMp6d2KnnqxLWAbtZ8JCjrQgeeuhRu5FT0iOrl%2BD1Nw5FB8tc5P6%2F0f8Vk93FMqwOCV%2Fj6Ux7dEhtij%2BvTmFJ4q2kbBEFtLmoHzzJxg0PqVZ8xCQLqubfroXt1oRrYwY0FRKgpXW8OLcdjM2UBWgG3f7bLu7Kdbwdr7iAwXski%2Fqzl3XtjXJSMaS2QA2sWA26W6yY0yY3rPVISpfSwYfY9aX0ghY4Wn3cBCBdeWpgBx%2FAQvu%2BKszJSdZdY%2FoQIVCgulqxkTf5iWxfiH11G8XTAVjvBc30A%3D%3D&X-Amz-Signature=22674f277187b4be738d1d253576bfffe294028c84abfaeff48793d6e29f57cf&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

## Errors:

If the username or email is unavailable, the user should see immediate feedback below in the input

![Register Input Error](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e17cee5f-88b1-4e63-a898-d64b07400024/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45EFTPR7CI%2F20200113%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200113T072107Z&X-Amz-Expires=86400&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnBXxEzbrzdMfx2h3X9KBqJ7OtJ0as5a%2BNZSh2Ni7pkQIgfzLDTAZGPsElmbsw8Z0e%2BJE8xeRqZ%2BoOkhllfiaJYXMqtAMIPBAAGgwyNzQ1NjcxNDkzNzAiDBSav0TD3%2BqAfsb0LSqRAzlpWV5QXn16xCAl952XIRPuuvDTXywm5qXor4myCJdF1phGAKfoKf2YxTqWOz5sX85lY7JJUZgdXDL%2F81u8QLt1In0wqw%2BF4X0QzG1IBtGmowiuGVLXla8h6dllOlyXyof7EH8nYPcGWWZYPUs2jD2BMCHbnfM8ZTQw3D%2BZQ2U1pV0HiOm2rKoIdWZzzTtbsScq%2FX4CExzjwZJZJEcj8Y1neZgCg77rzo5hp1UcSF61kGybga%2FFB%2FrnKH8bovo4C4VzWgAQs8d12omZOMCM3WtT3iypkWqmvPrQUd3xQKrM1CWevh%2FjtcihKPlpMytsKXxnTq82F9NlKtP6kPRIv6SZsKo2t9g4Tx3czoA%2FyzQZ3LMzbTkVbVwmIEdQUBTTSHz5SopjZlnsIOSgh6VjkeSgbOwZw2trLyxYzKi%2FLXDJdjFqsKC4BzkT4nn2RqepGeSPc3973LUQw6tK0MilJ4Sg0GBYgs5kq%2BFwas2wpRh18CjQctef0v93%2Fj%2BltJYtrV5ZbMGn6vYD2KzkOv%2F2nU48MIjB7%2FAFOusBoEqCjljzVX%2B9Jcui%2BSj8t48HGtu%2FWuTP75WLLtFjlCV1cI%2FCTcORKDb%2Bn6hI3RHK%2FTc9qThhKrgOhWhkqcdzohCnGimSe8N%2FXsLmy7zdj3DWmooVvApRgxJ4LGfiMDK8%2FRt4XE9mkdD%2BLf4wRwnHAD9aNzSrWWA0p0ZB5TUKGKR6si3OcAh3YWYoGC28sbMy1VeWVMr%2BDTBjPZ9G%2FiDcDyIRz72eJN%2FjXhHUUxWR0at%2F3GIDJ%2FVvICzX4YjlJWm%2FEe80j6%2BWgwWPgehBXXI0U4G7427ieg5fYgwDHsdJ52WufqTvBrTXYoN4eA%3D%3D&X-Amz-Signature=42e9befa75c52fc002037868af367a3e824431de7f1130e4d46ed8e4480a9c57&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

The user should see one of two error messages:

- Username / email is not available. You probably already have an account Try Logging In!
- Invalid Format

## Typing Validation

### Client

- The client sends debounced request `(500ms)` to the server endpoint `/validateFields` to check availability of **username** and **email**.

        fetch(`${SERVER_URL}/validateFields`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ username: value, email: value })
        });

- The client takes server response and either displays in green `Valid` or in red `Invalid + Condition` for `email` and `User Name`
- For `confirm password`, the client should validate whether password and confirm password matches.
- **Formik** will be used to validate the required pattern and required fields.
    - Alternatively, **HTML5** can be used to speed up custom field validation depending on implementation validation

### Server

- Server checks if the email, password and email is using the correct format.
    - username:  `/[a-z0-9]{2}/`
        - only lowercase, alphanumeric and more than 2 characters
    - password: `/[a-zA-Z0-9]{2,64}/`
    - email: `/^[a-zA-Z0-9.!#$%&’*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$/`
- Server checks whether the username exists in the database, on Mattermost or on GitLab and sends response

        { 
        	valid: true / false, 
        	message: 'error message' 
        }

- Server checks whether em

## Submission Validation:

### Client

The form should send a `POST` request to `/register` on the backend endpoint. The current endpoint is `/signup`. We are using a different endpoint so the code can be merged into the codebase without breaking existing code. The password should be encode  before being sent to the server.

    fetch(`${SERVER_URL}/register`, {
    	method: 'POST',
    	headers: {
    		'Content-Type': 'application/json'
    	},
    	body: JSON.stringify({
    		username,
    		fullName,
    		password: btoa(password),
    		email
    		})
    })
    

If the response is validated, the server should redirect user to confirm email link. 

### Server

The server should take the information and inserts the information into the db.

Prior to doing any database queries, the server must check for the following: 

- All fields are not empty
- All fields are valid using RegExp
- No existing username in database, `MatterMost`, and `GitLab`

Server returns 

    {
      success: true / false,
      errors: {
        username: 'error message for username',
        password: 'error message for password',
      }
    	username: 'the username that was created'
    }

# Login

## Inputs

![Login Form](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/45734f6e-a37f-4add-96aa-7beae7539eed/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45CARMREBP%2F20200113%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200113T071844Z&X-Amz-Expires=86400&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAlKJUW8%2FME6VKY7NtHS4YtacONhdNEN68go74Z0U%2BRBAiAsEPu5kjrEU%2BXE8c5zrgiPQ3FMsOfoqH0pLLQUfyP%2BViq0Awg%2FEAAaDDI3NDU2NzE0OTM3MCIMP7wmccypIdKRmYUMKpED3Ium6lB146PhkcnQyTqMJ29U5ETDFUoLwiJJpsaFaunpVzgOyrRBKNmN%2Bzy0wwYTnGQZzXW%2FKViJSWINUENynip8aWkl5WgxoTrbr3B19zgzKQ76fEUiAwMTGyIMcFglvEkDgSTr%2Ftfkko1u0N9N%2BKt3mk2NGGri2EENAgMFfFU%2FxUpWo2ystM4FvCiQJpaNbSTjuNGjthIhFOy2CwHxc3vFqlrbmbh1eHdCzQcyDuWqzNYCC3zBZUPS9H1o1LvHBZODjo%2FTI40vxnvUBhRET0%2FFVt78nysD8Z706sR2kGvB62TVx2eIbbl1RvBdKuqA8U7gaOWcHPfdPCSLKKFHMMHK%2BflF6RUkpnalGxFdiKUVoMkyxqVtmwD1l%2FAgqm%2B%2FpW6BMv7X%2FkpNYAVvA5uafILnT7mxmeEqocseLcGBqElkBvllX2xlFL2HChrqSOT0OleBZ0bmfFYvPep%2BwFSSNt%2Ff0AhJ0Mb2lf4mAnNDMNJDzCkWl9XGxR9bprXozmxON3KpdMf1745Jut3f0bnodjcwgZPw8AU67AEP2cvdW2CpylgSlgLvfLEra2GXLb7Urj1EWYFZP3jcVpS6nHeNEKHiybco1olSEZ3dYKgwKR1yU%2FRjpjudeAH1epQqXA3Dbx9r1uEVls34eiaHYoljuQ0%2FGwcjU0UEdHebM7JiYV2WQBTcFl%2BsPhIkTGBVWS6buf%2BeS5atBFH2khx8Fk9JTmuoi1DRijyW1mfh3Wtzgnax2yHmX8UJJeOVngGHr9i2CrmxWibkpTyjVoevJ84mC1ebXwE47ELOymO%2Fv7zQjIIVBFBMBxwIoGHb%2FIdAd0htQQrlKKR31Iqix%2F3OHm4EUG9xcDEtLQ%3D%3D&X-Amz-Signature=568df6ba81523ee087828b383143bb53ee7d14067157ce263da4c4f8d139ec72&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

## Errors

![Login Error](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/450e4518-49b5-40c1-a7ad-7673a91e781a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45KASV6GEL%2F20200113%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200113T072206Z&X-Amz-Expires=86400&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFSyB%2FG02MsFkPq29Cd4edCaJR%2FXjZFrJN7wlz0x3D%2FeAiEAhbQDIKVuq9zsyumS35hXkR2CP1ONUL8DV0hLDc5KFYkqtAMIOhAAGgwyNzQ1NjcxNDkzNzAiDO6h0KLKt0xvMvsoISqRA7o3GropIHndg45WJyfElXH5Mf0D%2FFEqfE2rzoneRApT0gdmDRbBA34rbpzrkyOHJL%2FBs3VqwPzeSWMbcYjWt%2FENrH0lpmhgoUlh3n3IfeHEzw0MSlmmE0oyJ6N8AaQrxuevM%2BEZocRbcor%2BpoqGyHGjrigTXrm1ieHP4NQlHUCWxD1KS0wiloqUgc4leDBhCsWmyKNCJzpAy59l1kqwcsqG5V8IIntvcHECdAmmz6mIGHn5k61na4neRc7J%2Fg5VWtdZWletFNAiIvXNbpjnAlf8Xt7DoYpwDVCvmZrLdG8c%2BlNQISXlx17Utkj1K8%2B4yBqC9xC%2FcTZGP8IqcGQIWLnzC6X6Brxsq2aAzA7GN%2FLnCv8aBoSAlgSC1SPf4ULj2CZ0iu%2FQNShfIdEAiOpufT9PxhCNfOeC5JYeBEtRyn3YfTZYzze2W6cyiTdabxcL6BoFeFzVca6Y6nf6d98h2TlcmBkfcv4JmP6Pg3lHtgdFnkZiU%2FaGjoIKSB4Fmi6IzDkzJ2bDkvsbuYDjoqY4kROsMLWD7%2FAFOusBk0eWdUf9UoErdilzsprScfnIHPiHb0hk6GCbaB6WaGdjyCSp%2FJr%2FSyWVw1unVxriCnh5FTWukurJvqApXTadTATzA%2BTV3J3ykLWqx6XKfbHjPj9K1V8J7VVQ67SMIzUlQMThjy4ITtRgO7OEQ7fTPVFIfwydHkdBWgPpuHSX4XQiO8CStq5MtAeGch6SpeQS8MtFmioywHB7mUOgAluOMPwj565yLudkDoKuZsA61bVHopG5xFpKVTEZjXARtdE1pCxwhKU9g4%2FOTz10mNoYSBROd5%2FhLybe7Ja3qQoYdCmXB6Lkgy6N5IxpbQ%3D%3D&X-Amz-Signature=bed46538dd2d2a8dc43cf33deb75c099486e7a7e54926a6a80bf2bc2fa92adec&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

Errors are returned from the server and displayed on a warning `div` 

## Typing Validation

Not required

## Submission Validation

### Client

- Checks for any empty fields using HTML5
- Encodes password before sending POST request.

    fetch(`${SERVER_URL}/login`, {
    	method: 'POST',
    	headers: {
    		'Content-Type': 'application/json'
    	},
    	body: {
    		JSON.stringify({
    			username, // or email
    			password: btoa(password)
    		})
    	}
    })

Client will redirect user to reconfirm email page is email is not confirmed.

Otherwise, client will redirect user to the [c0d3.com](http://c0d3.com) home page. 

### Server

- Check for any empty fields
- Checks database for existing username
- Validates user entered password matches
- The server should validate whether the user has confirm the email.

Current Implementation

    {
    	success: true / false,
    	user: // Information from Passport Local
    }

 Decision to keep current implementation

