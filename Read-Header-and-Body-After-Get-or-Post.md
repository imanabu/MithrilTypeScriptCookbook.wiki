## Problem

You want to read the HTTP status after issuing a POST or GET

## Solution

The following code will get the HTTP Status code, an item from the HTTP header with "message" as its title, and Json coded Body.

    m.request(
               {
                    method: "POST",
                    url: "/example/greeter",
                    data: payload,
                    withCredentials: true,
                    extract: (xhr) => {
                        return {
                            status:  xhr.status,
                            message: xhr.getResponseHeader("message"),
                            body: xhr.responseText
                        }
                    }
                }
            )
                .then(resp => {
                    let j = JSON.parse(resp.body);
                    alert(`Awesome! ${resp.status} ${j.greeting}, ${resp.message}`);
                }).catch(why => {
                  
                    alert(`Not OK: ${why}`)
            })