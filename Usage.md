    Sub Example
	
        Dim client As XHttpClient
        client.Initialize("http://example.com/api/")
	
        Dim request As XHttpRequest
        request.Initialize("client","GET")
        request.UserAgent = "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/41.0.2227.0 Safari/537.36"
        request.Cookies.Put("sessionCookie","982137")
	
        client.Execute(request)
		.OnSuccess(Me,"Success")
		.OnError(Me,"Error")
	
    End Sub

    Sub Success
	
	
    End Sub

    Sub Error
	
    End Sub

