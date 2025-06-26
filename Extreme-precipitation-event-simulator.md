# Precipitation Data Processing R Scripts Documentation

## Overview

This repository contains a suite of R scripts designed for processing and transforming precipitation data. The scripts implement a comprehensive workflow for aggregating sub-daily precipitation data, calculating percentiles, and applying stretching transformations while maintaining mass balance. The system is particularly useful for climate research, hydrological modeling, and extreme weather analysis.

## Repository Structure

### Data Files
- **`seasonal.csv`** - Historical seasonal precipitation data (122 records, 1900-1930)
  - Columns: Year, Season, Precipitation
  - Contains quarterly precipitation totals by year
  
- **`short.csv`** - Sub-daily precipitation measurements (34 records)
  - Columns: date (YYYY-MM-DD HH:MM), Precipitation
  - Contains hourly precipitation data starting from 1991-01-01

### R Scripts

#### 1. `createDailyPrecip.r` - Data Aggregation
**Purpose**: Converts sub-daily precipitation measurements to daily totals

**Key Features**:
- Aggregates hourly/sub-daily data to daily precipitation sums
- Applies configurable minimum threshold (default: 0.1 mm)
- Handles date parsing and validation
- Generates JSON metadata with processing statistics

**Function**: `aggregate_daily_precipitation()`
```r
aggregate_daily_precipitation(
  input_file = "precip.csv",           # Input sub-daily data
  output_file = "daily_precipitation.csv",  # Output daily totals
  threshold = 0.1                      # Minimum precipitation threshold (mm)
)
```

**Outputs**:
- Daily precipitation CSV with Date and Precipitation columns
- JSON metadata file with processing statistics

#### 2. `stretch.r` - Basic Precipitation Stretching
**Purpose**: Applies percentile-based stretching transformation to precipitation data

**Key Features**:
- Calculates precipitation percentiles for non-zero values
- Applies differential stretching based on percentile thresholds
- Uses configurable scaling factors and stretch amounts
- Preserves zero precipitation days

**Function**: `calculate_stretched_precipitation()`
```r
calculate_stretched_precipitation(
  input_file = "daily_precipitation.csv",
  output_file = "precipitation_stretched.csv",
  threshold_percentile = 95,    # Percentile threshold for enhanced stretching
  stretch_amount = 1.0,         # Stretch intensity (1.0 = 100%)
  scaling_factor = 1.0          # Non-linear scaling exponent
)
```

**Stretching Formula**:
- **For percentiles ≥ threshold**: `(1 + ((percentile - threshold)/(100 - threshold))^scaling_factor * stretch_amount) * precipitation`
- **For percentiles < threshold**: `(1 - sign(stretch_amount) * ((threshold - percentile)/threshold)^scaling_factor) * precipitation`

#### 3. `stretch_mass_balanced.r` - Mass-Balanced Stretching
**Purpose**: Advanced stretching that automatically maintains total precipitation mass balance

**Key Features**:
- Implements iterative optimization to preserve total precipitation
- Uses bisection method to find optimal scaling factor
- Maintains mass balance within specified tolerance
- Comprehensive error checking and convergence monitoring

**Function**: `calculate_mass_balanced_stretched_precipitation()`
```r
calculate_mass_balanced_stretched_precipitation(
  input_file = "daily_precipitation.csv",
  output_file = "precipitation_stretched.csv",
  threshold_percentile = 95,
  stretch_amount = 1.0,
  initial_scaling_factor = 1.0,
  tolerance = 0.001,           # Mass balance tolerance
  max_iterations = 100         # Maximum optimization iterations
)
```

**Mass Balance Algorithm**:
1. Calculate target sum (original precipitation total)
2. Use bisection method to optimize scaling factor
3. Iterate until `|stretched_sum - original_sum| < tolerance`
4. Generate detailed convergence statistics

#### 4. `stretchSubDailyPrecipitation.r` - Sub-daily Application
**Purpose**: Applies daily stretch ratios to sub-daily precipitation measurements

**Key Features**:
- Merges daily stretch ratios with sub-daily timestamps
- Preserves temporal resolution while applying daily transformations
- Handles missing data and date alignment
- Maintains original and stretched precipitation columns

**Function**: `apply_stretch_ratios()`
```r
apply_stretch_ratios(
  daily_file = "precipitation_stretched.csv",      # Daily stretch ratios
  subdaily_file = "precip.csv",                   # Sub-daily measurements
  output_file = "stretched_subdaily_precipitation.csv"
)
```

## Workflow Process

### Standard Processing Pipeline

1. **Data Preparation**
   ```r
   # Aggregate sub-daily to daily
   daily_data <- aggregate_daily_precipitation("short.csv", "daily_precipitation.csv")
   ```

2. **Apply Stretching Transformation**
   ```r
   # Option A: Basic stretching
   stretched_data <- calculate_stretched_precipitation()
   
   # Option B: Mass-balanced stretching (recommended)
   stretched_data <- calculate_mass_balanced_stretched_precipitation()
   ```

3. **Apply to Sub-daily Data** (Optional)
   ```r
   # Apply daily stretch ratios to sub-daily measurements
   subdaily_stretched <- apply_stretch_ratios()
   ```

### Output Data Structure

#### Daily Precipitation Output
- **Date**: YYYY-MM-DD format
- **Precipitation**: Daily total (mm)
- **Percentile**: Precipitation percentile (0-100)
- **StretchedPrecipitation**: Transformed precipitation value
- **StretchRatio**: Ratio of stretched to original precipitation

#### Sub-daily Stretched Output
- **DateTime**: Original timestamp (YYYY-MM-DD HH:MM)
- **OriginalPrecipitation**: Original sub-daily measurement
- **StretchedPrecipitation**: Transformed measurement
- **DailyStretchRatio**: Applied daily stretch ratio

## Technical Implementation Details

### Percentile Calculation Method
- Uses R's `rank()` function with "average" ties method
- Percentiles calculated as: `(rank - 1) / (n - 1) * 100`
- Only non-zero precipitation values included in percentile calculation
- Zero precipitation days assigned NA percentiles

### Mass Balance Optimization
- **Algorithm**: Bisection method for root finding
- **Objective**: Minimize `|Σ(stretched) - Σ(original)|`
- **Bounds**: Initial search range [0.1, 10.0] for scaling factor
- **Convergence**: Absolute difference < tolerance threshold

### Error Handling
- Comprehensive input validation
- Date format verification and parsing
- Missing data identification and reporting
- Convergence monitoring with iteration limits

## Configuration Parameters

### Stretching Parameters
- **`threshold_percentile`**: Percentile above which enhanced stretching applies (typically 90-99)
- **`stretch_amount`**: Intensity of stretching transformation (0.0 = no change, 1.0 = 100% increase)
- **`scaling_factor`**: Non-linearity exponent (1.0 = linear, <1.0 = concave, >1.0 = convex)

### Processing Parameters
- **`threshold`**: Minimum precipitation to retain (removes measurement noise)
- **`tolerance`**: Mass balance convergence criterion
- **`max_iterations`**: Maximum optimization attempts

## Use Cases and Applications

### Climate Research
- **Extreme Event Analysis**: Enhance precipitation extremes while preserving overall patterns
- **Scenario Generation**: Create modified precipitation scenarios for impact studies
- **Data Correction**: Adjust for systematic biases in precipitation measurements

### Hydrological Modeling
- **Sensitivity Analysis**: Test model response to precipitation changes
- **Climate Change Studies**: Generate future precipitation scenarios
- **Uncertainty Quantification**: Explore precipitation variability impacts

### Meteorological Applications
- **Bias Correction**: Adjust model output precipitation
- **Data Quality Control**: Identify and correct precipitation anomalies
- **Temporal Downscaling**: Maintain daily patterns in sub-daily applications

## Quality Assurance Features

### Metadata Generation
All scripts generate comprehensive JSON metadata files containing:
- Processing parameters and settings
- Input/output data statistics
- Mass balance verification (where applicable)
- Generation timestamps and R version info

### Validation Checks
- Input file existence and format verification
- Required column presence validation
- Date parsing and range checking
- Mass balance error quantification
- Convergence monitoring and reporting

## Dependencies

### Required R Packages
- **`lubridate`**: Date/time manipulation and parsing
- **`jsonlite`**: JSON metadata file generation (optional, manual fallback provided)

### Installation
```r
# Install required packages
install.packages(c("lubridate", "jsonlite"))
```

## Example Usage

### Complete Workflow Example
```r
# 1. Aggregate sub-daily data to daily totals
daily_result <- aggregate_daily_precipitation(
  input_file = "short.csv",
  output_file = "daily_precipitation.csv",
  threshold = 0.1
)

# 2. Apply mass-balanced stretching
stretched_result <- calculate_mass_balanced_stretched_precipitation(
  input_file = "daily_precipitation.csv",
  output_file = "precipitation_stretched.csv",
  threshold_percentile = 95,
  stretch_amount = 0.5,  # 50% increase for extremes
  tolerance = 0.001
)

# 3. Apply stretching to sub-daily data
subdaily_result <- apply_stretch_ratios(
  daily_file = "precipitation_stretched.csv",
  subdaily_file = "short.csv",
  output_file = "stretched_subdaily_precipitation.csv"
)
```

### Custom Parameter Example
```r
# High-intensity stretching for extreme events
extreme_analysis <- calculate_mass_balanced_stretched_precipitation(
  threshold_percentile = 99,    # Only top 1% affected
  stretch_amount = 2.0,         # 200% increase
  scaling_factor = 0.5,         # Concave scaling
  tolerance = 0.0001           # High precision mass balance
)
```

## Performance Considerations

- **Memory Usage**: Scales linearly with data size
- **Processing Time**: Mass balance optimization adds ~1-10 seconds per dataset
- **Disk Space**: Generates 2-3x original data size (original + stretched + metadata)
- **Precision**: Mass balance typically achieved to <0.001% error

## Troubleshooting

### Common Issues
1. **Date Parsing Errors**: Verify input date format matches expected "YYYY-MM-DD HH:MM"
2. **Mass Balance Non-convergence**: Increase `max_iterations` or adjust `tolerance`
3. **Missing Dependencies**: Install required packages with `install.packages()`
4. **File Path Issues**: Ensure input files exist and output directories are writable

### Debug Mode
Enable verbose output by examining intermediate results:
```r
# Check data structure after each step
str(daily_data)
summary(stretched_data$StretchRatio)
```

## Version Information

- **Compatibility**: R version 3.6+ recommended
- **Platform**: Cross-platform (Windows, macOS, Linux)
- **License**: LGPL 2.1
- **Last Updated**: June 25, 2025

This documentation provides comprehensive guidance for using the precipitation processing scripts for research and operational applications. For additional support or feature requests, please refer to the repository issues or contact the maintainers.