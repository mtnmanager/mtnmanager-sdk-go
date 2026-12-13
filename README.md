# MtnManager Go SDK

SDK for interacting with the MtnManager API, providing real-time access to your ski resort’s public operational data.

For more information, please visit [https://docs.mtnmanager.com/developer/](https://docs.mtnmanager.com/developer/)

## Installation

Install the following dependencies:

```sh
go get github.com/stretchr/testify/assert
go get golang.org/x/net/context
```

Put the package under your project folder and add the following in import:

```go
import mtnmanager "github.com/mtnmanager/mtnmanager-sdk-go/mtnmanager"
```

## Documentation for API Endpoints

All URIs are relative to *https://your-resort.mtnmanager.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*MtnManagerAPI* | [**GetAmenities**](docs/MtnManagerAPI.md#getamenities) | **Get** /api/v1/report/amenities | Get amenities
*MtnManagerAPI* | [**GetFullReport**](docs/MtnManagerAPI.md#getfullreport) | **Get** /api/v1/report | Get full report
*MtnManagerAPI* | [**GetHours**](docs/MtnManagerAPI.md#gethours) | **Get** /api/v1/report/hours | Get operating hours
*MtnManagerAPI* | [**GetLifts**](docs/MtnManagerAPI.md#getlifts) | **Get** /api/v1/report/lifts | Get lifts
*MtnManagerAPI* | [**GetMenus**](docs/MtnManagerAPI.md#getmenus) | **Get** /api/v1/report/amenities/menus | Get menus
*MtnManagerAPI* | [**GetOverview**](docs/MtnManagerAPI.md#getoverview) | **Get** /api/v1/report/overview | Get overview
*MtnManagerAPI* | [**GetParkingLots**](docs/MtnManagerAPI.md#getparkinglots) | **Get** /api/v1/report/parking-lots | Get parking lots
*MtnManagerAPI* | [**GetRuns**](docs/MtnManagerAPI.md#getruns) | **Get** /api/v1/report/runs | Get runs
*MtnManagerAPI* | [**GetSnow**](docs/MtnManagerAPI.md#getsnow) | **Get** /api/v1/report/snow | Get snow conditions
*MtnManagerAPI* | [**GetSummerTrails**](docs/MtnManagerAPI.md#getsummertrails) | **Get** /api/v1/report/summer-trails | Get summer trails
*MtnManagerAPI* | [**GetTerrainParks**](docs/MtnManagerAPI.md#getterrainparks) | **Get** /api/v1/report/terrain-parks | Get terrain parks
*MtnManagerAPI* | [**GetTrailMaps**](docs/MtnManagerAPI.md#gettrailmaps) | **Get** /api/v1/report/trail-maps | Get trail maps
*MtnManagerAPI* | [**GetWeather**](docs/MtnManagerAPI.md#getweather) | **Get** /api/v1/report/weather | Get weather
*MtnManagerAPI* | [**GetWebcamHistory**](docs/MtnManagerAPI.md#getwebcamhistory) | **Get** /api/v1/report/webcam/{uuid}/history | Get webcam history
*MtnManagerAPI* | [**GetWebcams**](docs/MtnManagerAPI.md#getwebcams) | **Get** /api/v1/report/webcams | Get webcams


## Documentation For Models

 - [Allergen](docs/Allergen.md)
 - [Amenity](docs/Amenity.md)
 - [AmenityCalendarEntry](docs/AmenityCalendarEntry.md)
 - [AmenityCategory](docs/AmenityCategory.md)
 - [AmenityMenuSummary](docs/AmenityMenuSummary.md)
 - [AmenitySchedule](docs/AmenitySchedule.md)
 - [AmenityStatus](docs/AmenityStatus.md)
 - [AppConfig](docs/AppConfig.md)
 - [CalendarDay](docs/CalendarDay.md)
 - [ClosureReason](docs/ClosureReason.md)
 - [CurrentWeather](docs/CurrentWeather.md)
 - [CurrentWeatherImperial](docs/CurrentWeatherImperial.md)
 - [CurrentWeatherMetric](docs/CurrentWeatherMetric.md)
 - [DailyForecast](docs/DailyForecast.md)
 - [DailyForecastImperial](docs/DailyForecastImperial.md)
 - [DailyForecastMetric](docs/DailyForecastMetric.md)
 - [DayOfWeek](docs/DayOfWeek.md)
 - [DietaryTag](docs/DietaryTag.md)
 - [EntityImage](docs/EntityImage.md)
 - [FeatureSize](docs/FeatureSize.md)
 - [FeatureType](docs/FeatureType.md)
 - [FullReport](docs/FullReport.md)
 - [GeoBounds](docs/GeoBounds.md)
 - [GeoPoint](docs/GeoPoint.md)
 - [GeometryMode](docs/GeometryMode.md)
 - [HourlyForecast](docs/HourlyForecast.md)
 - [HourlyForecastImperial](docs/HourlyForecastImperial.md)
 - [HourlyForecastMetric](docs/HourlyForecastMetric.md)
 - [LabelOffset](docs/LabelOffset.md)
 - [Language](docs/Language.md)
 - [Lift](docs/Lift.md)
 - [LiftCalendarEntry](docs/LiftCalendarEntry.md)
 - [LiftSchedule](docs/LiftSchedule.md)
 - [LiftStatus](docs/LiftStatus.md)
 - [LiftType](docs/LiftType.md)
 - [LinkedLift](docs/LinkedLift.md)
 - [MarkerIcon](docs/MarkerIcon.md)
 - [Menu](docs/Menu.md)
 - [MenuAvailability](docs/MenuAvailability.md)
 - [MenuItem](docs/MenuItem.md)
 - [MenuKind](docs/MenuKind.md)
 - [MenuPdf](docs/MenuPdf.md)
 - [MenuPriceVariant](docs/MenuPriceVariant.md)
 - [MenuSection](docs/MenuSection.md)
 - [OperatingHours](docs/OperatingHours.md)
 - [Overview](docs/Overview.md)
 - [OverviewLifts](docs/OverviewLifts.md)
 - [OverviewNews](docs/OverviewNews.md)
 - [OverviewRuns](docs/OverviewRuns.md)
 - [OverviewSummerTrails](docs/OverviewSummerTrails.md)
 - [OverviewTerrainParks](docs/OverviewTerrainParks.md)
 - [ParkingLot](docs/ParkingLot.md)
 - [ParkingLotStatus](docs/ParkingLotStatus.md)
 - [PathUuid](docs/PathUuid.md)
 - [PowderAlerts](docs/PowderAlerts.md)
 - [Region](docs/Region.md)
 - [ResortInfo](docs/ResortInfo.md)
 - [ResortStatus](docs/ResortStatus.md)
 - [Run](docs/Run.md)
 - [RunDifficulty](docs/RunDifficulty.md)
 - [RunStatus](docs/RunStatus.md)
 - [Schedule](docs/Schedule.md)
 - [SeasonPeriod](docs/SeasonPeriod.md)
 - [SeasonType](docs/SeasonType.md)
 - [SnowMetrics](docs/SnowMetrics.md)
 - [SnowReport](docs/SnowReport.md)
 - [SummerTrail](docs/SummerTrail.md)
 - [SummerTrailActivity](docs/SummerTrailActivity.md)
 - [SummerTrailDifficulty](docs/SummerTrailDifficulty.md)
 - [SummerTrailDifficultyType](docs/SummerTrailDifficultyType.md)
 - [SummerTrailStatus](docs/SummerTrailStatus.md)
 - [SurfaceCondition](docs/SurfaceCondition.md)
 - [TerrainPark](docs/TerrainPark.md)
 - [TerrainParkFeature](docs/TerrainParkFeature.md)
 - [TerrainParkFeatureStatus](docs/TerrainParkFeatureStatus.md)
 - [TerrainParkStatus](docs/TerrainParkStatus.md)
 - [TrailMapElementOneOf](docs/TrailMapElementOneOf.md)
 - [TrailMapElementOneOf1](docs/TrailMapElementOneOf1.md)
 - [TrailMapElementOneOf2](docs/TrailMapElementOneOf2.md)
 - [TrailMapElementOneOf3](docs/TrailMapElementOneOf3.md)
 - [TrailMapElementOneOf4](docs/TrailMapElementOneOf4.md)
 - [TrailMapElementOneOf5](docs/TrailMapElementOneOf5.md)
 - [TrailMapElementOneOf6](docs/TrailMapElementOneOf6.md)
 - [TrailMapElementOneOf7](docs/TrailMapElementOneOf7.md)
 - [TrailMapStaticElementOneOf](docs/TrailMapStaticElementOneOf.md)
 - [TrailMapStaticElementOneOf1](docs/TrailMapStaticElementOneOf1.md)
 - [TrailMapStaticElementOneOf2](docs/TrailMapStaticElementOneOf2.md)
 - [TrailMapStaticElementOneOf3](docs/TrailMapStaticElementOneOf3.md)
 - [TrailMapStaticElementOneOf4](docs/TrailMapStaticElementOneOf4.md)
 - [TrailMapStaticElementOneOf5](docs/TrailMapStaticElementOneOf5.md)
 - [TrailMapStaticElementOneOf6](docs/TrailMapStaticElementOneOf6.md)
 - [TrailMapStaticPath](docs/TrailMapStaticPath.md)
 - [TrailMapSummary](docs/TrailMapSummary.md)
 - [UnitPreference](docs/UnitPreference.md)
 - [Weather](docs/Weather.md)
 - [WeatherConditionCode](docs/WeatherConditionCode.md)
 - [Webcam](docs/Webcam.md)
 - [WebcamHistoryFrame](docs/WebcamHistoryFrame.md)
 - [WebcamHistoryResponse](docs/WebcamHistoryResponse.md)


## Documentation For Authorization

Endpoints do not require authorization.
