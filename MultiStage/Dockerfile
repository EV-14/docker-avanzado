FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src

COPY MultiStage.csproj .
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS final
WORKDIR /app
COPY --from=build /app .

USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "MultiStage.dll"]