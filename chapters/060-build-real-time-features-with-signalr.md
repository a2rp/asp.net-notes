# Chapter 060 - Build Real-Time Features with SignalR

SignalR lets a server and connected clients exchange messages in real time. It is useful for chat, notifications, live dashboards, collaborative status, and other features where clients should receive updates without repeatedly polling.

SignalR prefers WebSockets when available and can use other transports when needed. The server-side hub provides a high-level method-based interface for communication. SignalR handles connection details and client messaging.

## Register SignalR and map a hub

Add SignalR services and map a hub endpoint:

~~~csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSignalR();

var app = builder.Build();
app.MapHub<ChatHub>("/chatHub");
app.Run();
~~~

Clients connect to `/chatHub`. The client library must be included in the browser app or installed for the relevant client platform. Configure cross-origin access deliberately if the client is hosted on a different origin.

## Create a hub

A hub is a class through which clients can call server methods and the server can send messages to clients:

~~~csharp
using Microsoft.AspNetCore.SignalR;

public sealed class ChatHub : Hub
{
    public async Task SendMessage(string user, string message)
    {
        var cleanUser = user.Trim();
        var cleanMessage = message.Trim();
        if (cleanUser.Length is 0 or > 40 || cleanMessage.Length is 0 or > 500)
        {
            throw new HubException("Message is not valid.");
        }

        await Clients.All.SendAsync("ReceiveMessage", cleanUser, cleanMessage);
    }
}
~~~

A client invokes `SendMessage`. The hub broadcasts a `ReceiveMessage` event to all connected clients. Validate messages and authorize users before broadcasting. Do not trust a display name supplied by the client when identity is available from the authenticated connection.

Hubs are transient. Do not store per-connection state in hub instance fields. Use `Context.ConnectionId`, `Context.User`, and injected services as appropriate. Persist important messages in a database rather than relying on an in-memory hub.

## Connect from a browser

A browser client can create a connection, register a callback, and invoke a hub method:

~~~javascript
const connection = new signalR.HubConnectionBuilder()
  .withUrl("/chatHub")
  .withAutomaticReconnect()
  .build();

connection.on("ReceiveMessage", (user, message) => {
  const row = document.createElement("li");
  row.textContent = `${user}: ${message}`;
  document.querySelector("#messages").appendChild(row);
});

await connection.start();
await connection.invoke("SendMessage", "Mina", "Hello everyone");
~~~

Use `textContent` to display untrusted messages as text. Do not place chat messages into `innerHTML`. The client library should be installed or included as part of the application's assets; the snippet assumes `signalR` is available.

Automatic reconnect handles some temporary connection interruptions, but it does not guarantee that every message sent during disconnection is delivered. The client should show connection state and handle a failed start or reconnect. Important events may require persistence and a resynchronization endpoint.

## Send to a caller or group

SignalR can send messages to all clients, one caller, a group, or a user identity:

~~~csharp
await Clients.Caller.SendAsync("Notice", "Your request was received");
await Clients.Others.SendAsync("Notice", "A participant joined");
await Clients.Group("course-12").SendAsync("LessonUpdated", lessonId);
~~~

Groups are useful for distributing updates to a subset of connections. Add a connection to a group only after validating that the user may access the corresponding resource:

~~~csharp
public async Task JoinCourse(int courseId)
{
    var allowed = await courseAccess.CanViewAsync(Context.User, courseId);
    if (!allowed)
    {
        throw new HubException("Access denied.");
    }

    await Groups.AddToGroupAsync(Context.ConnectionId, $"course-{courseId}");
}
~~~

A group name is not a security boundary by itself. Do not let a caller join arbitrary private groups without authorization. Groups are connection management, not a replacement for checking access when sending or receiving data.

## Require authentication

Protect a hub using authorization:

~~~csharp
[Authorize]
public sealed class PrivateUpdatesHub : Hub
{
    public override async Task OnConnectedAsync()
    {
        var userId = Context.User?.FindFirstValue(ClaimTypes.NameIdentifier);
        if (userId is null)
        {
            Context.Abort();
            return;
        }

        await base.OnConnectedAsync();
    }
}
~~~

Authentication must already be configured in the app. For private messages, use trusted user identity and authorization policies. Be careful with browser bearer token transport. Tokens in query parameters can be logged by servers and proxies; use the client library's supported token mechanism and redact sensitive query values in logs if the transport requires them.

## Understand scaling and connection lifetime

A SignalR connection stays open, so it uses server resources. Set sensible limits, monitor active connections, and consider how reconnects behave during deployments or network interruptions.

When running multiple server instances, connections may be spread across instances. A scale-out mechanism, such as a supported backplane or managed SignalR service, may be required so a message sent on one instance reaches clients connected to another. Sticky sessions may also be relevant depending on the hosting and transport configuration.

Do not assume an in-process `Clients.All` call reaches every connection across a multi-instance deployment unless scale-out is configured. Test the deployed topology.

## Use SignalR where it fits

SignalR is good for server-initiated updates and interactive communication. It is not a replacement for ordinary HTTP APIs when a client can request a resource and receive a complete response. Use a normal API for initial state, and SignalR for subsequent changes when that makes the user experience better.

Plan for reconnection, missed messages, duplicate events, and ordering. If clients need a durable event history, store events and let a reconnecting client fetch missed state.

## Exercises with answers

1. **What problem does SignalR solve?**
   Answer: Real-time communication between servers and connected clients without constant polling.

2. **What is a hub?**
   Answer: A high-level server endpoint where clients invoke methods and the server sends messages to clients.

3. **Should a hub store per-connection data in instance fields?**
   Answer: No. Hub instances are transient; use connection context or appropriate shared storage.

4. **Does automatic reconnect guarantee that no messages are missed?**
   Answer: No. Important data may need persistence and resynchronization after reconnect.

5. **Is a SignalR group name enough to authorize access?**
   Answer: No. The server must verify the user's permission before joining or receiving private updates.

6. **Why may a multi-instance deployment need a backplane or managed service?**
   Answer: Clients connected to different instances need messages distributed across those instances.

7. **Why use `textContent` for chat messages?**
   Answer: It renders message text without interpreting it as executable HTML.

## Solved coding challenge: course progress updates

Create a hub that lets a signed-in user join a course group only if a service confirms access, then send progress updates to that group.

~~~csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;

[Authorize]
public sealed class CourseProgressHub(ICourseAccess courseAccess) : Hub
{
    public async Task JoinCourse(int courseId)
    {
        if (courseId <= 0 || !await courseAccess.CanViewAsync(Context.User, courseId))
        {
            throw new HubException("Course access is not allowed.");
        }

        await Groups.AddToGroupAsync(Context.ConnectionId, GroupName(courseId));
    }

    public Task PublishProgress(int courseId, int percent)
    {
        if (percent is < 0 or > 100)
        {
            throw new HubException("Progress must be between 0 and 100.");
        }

        return Clients.Group(GroupName(courseId))
            .SendAsync("ProgressChanged", courseId, percent);
    }

    private static string GroupName(int courseId) => $"course-{courseId}";
}
~~~

In a production app, also authorize who may publish updates, persist important progress through an application service, and configure scale-out when multiple server instances are used. A user's permission to view a course does not automatically grant permission to publish progress for every learner.

**Why this is a solution:** the hub requires authentication, checks access before joining a private group, validates the progress range, and sends updates to a clearly scoped group.

## Chapter recap

- SignalR provides real-time server-to-client and client-to-server communication.
- Hubs route messages to all clients, callers, users, or groups.
- Validate and authorize every hub action, especially group membership and publishing.
- Handle reconnects, persistence, and missed messages deliberately.
- Configure scale-out for multi-instance deployments.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
