# Release Procedure

## Ensure latest Gateway proto file

 Goto the '/gateway-protocol/csharp-protocol' and ensure that the zeebe dependency uses the latest Zeebe version.
 After that run mvn to copy the latest gateway protobuf file.

```shell
$ cd gateway-protocol/csharp-protocol/
$ vim pom.xml # check zeebe dependency
$ mvn clean install
```

After running maven the latest gateway protobuf file was downloaded and copied to the target folder.
It is now possible to run either `gen-grpc.sh` or `win-gen-grpc.sh` depending on the current enviroment.
This will generate the `Gateway.cs` and `GatewayGrpc.cs` files in the `Client/Impl/proto` directory.

## Build the Client project

Use your IDE or `dotnet` to build a release artifact.

## Nuget release

For reference https://docs.microsoft.com/en-us/nuget/quickstart/create-and-publish-a-package-using-visual-studio-net-framework

### Adjust the .nuspec file

Adjust the `Client.nuspec` file, modify the release notes and version number.

```shell
vim Client/Client.nuspec
```

### Pack the nuget package

```shell
cd Client/
nuget pack Client.csproj -Prop Configuration=Release
```
Use the release configuration if you build an release artifact under `bin/release`.

### Publish the nuget package

**Note:** You need the API key from nuget.org to publish the release.

```shell
nuget push zb-client.0.2.0.nupkg API_KEY -Source https://api.nuget.org/v3/index.json
```

You should see a similar output:

```
Pushing zb-client.0.2.0.nupkg to 'https://www.nuget.org/api/v2/package'...
  PUT https://www.nuget.org/api/v2/package/
  Created https://www.nuget.org/api/v2/package/ 172575ms
Your package was pushed.
```

## Test the release

Wait until the nuget package was verified.

 * Create a new example project which uses the released package.
 * Download the latest Zeebe distribution.
 * Start the broker with the SimpleMonitor Exporter
 * Start Simple Monitor
 * Verify your client example with the simple monitor

## Release on github

 Create a new release with the corresponding version on github.
