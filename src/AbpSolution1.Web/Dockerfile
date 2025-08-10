#FROM mcr.microsoft.com/dotnet/aspnet:9.0
#COPY bin/Release/net9.0/publish/ app/
#WORKDIR /app
#ENV ASPNETCORE_URLS=http://+:80
#ENTRYPOINT ["dotnet", "AbpSolution1.Web.dll"]


# Build stage
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore src/AbpSolution1.Web/AbpSolution1.Web.csproj
RUN dotnet publish src/AbpSolution1.Web/AbpSolution1.Web.csproj -c Release -o /app/publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:44386
ENTRYPOINT ["dotnet", "AbpSolution1.Web.dll"]
