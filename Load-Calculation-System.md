# Combined Flow and Chemistry Time Series Generator
## Technical Documentation

### Overview

This document provides comprehensive technical documentation for the Combined Flow and Chemistry Time Series Generator, a Python application that generates correlated time series data for hydrological flow and water chemistry parameters, calculates pollutant loads, and performs statistical analysis.

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Data Input and Processing](#data-input-and-processing)
3. [Time Series Generation Methods](#time-series-generation-methods)
4. [Load Calculations](#load-calculations)
5. [Statistical Analysis](#statistical-analysis)
6. [Database Design](#database-design)
7. [Performance Optimizations](#performance-optimizations)
8. [Configuration](#configuration)
9. [Usage Examples](#usage-examples)
10. [API Reference](#api-reference)

---

## System Architecture

### Core Components

```
CombinedFlowChemistryGenerator
├── Configuration Management
├── Data Input Processing
├── Time Series Generation
│   ├── Flow Generation (Standard Method)
│   └── Chemistry Generation (Enhanced Refinement)
├── Load Calculation Engine
├── Statistical Analysis Module
└── Database Management
    ├── Normalized Schema
    ├── Views for Compatibility
    └── Performance Optimization
```

### Processing Pipeline

```
1. Load Configuration (JSON) → 
2. Read Input Data (CSV) → 
3. Generate Time Series Combinations → 
4. Create Flow:Chemistry Tuples → 
5. Calculate Loads → 
6. Compute Statistics → 
7. Save to Database
```

---

## Data Input and Processing

### Input Data Format

The system expects two CSV files with the following structure:

**Flow Data (Flows.csv):**
```csv
Date,Flow
01/01/2020,1.5
02/01/2020,2.3
...
```

**Chemistry Data (Chemistry.csv):**
```csv
Date,Chemistry
01/01/2020,45.2
02/01/2020,38.7
...
```

### Data Preprocessing

#### Date Parsing
The system attempts multiple date formats in order:
1. `%d/%m/%Y` (DD/MM/YYYY)
2. `%Y-%m-%d` (YYYY-MM-DD)
3. `%m/%d/%Y` (MM/DD/YYYY)
4. `%Y/%m/%d` (YYYY/MM/DD)
5. `%d-%m-%Y` (DD-MM-YYYY)
6. Pandas automatic parsing (fallback)

#### Data Cleaning Process
```python
# Remove missing values
df = df.dropna(subset=[value_col])

# Convert to numeric, coerce errors to NaN
df[value_col] = pd.to_numeric(df[value_col], errors='coerce')

# Remove NaN values after conversion
df = df.dropna()

# Sort by date and remove duplicates
df = df.sort_values('parsed_date').drop_duplicates(subset=['parsed_date'])
```

#### Statistical Summary
For each dataset, the system calculates:
- **Mean** (`μ = Σx_i / n`)
- **Variance** (`σ² = Σ(x_i - μ)² / (n-1)`)
- **Standard Deviation** (`σ = √σ²`)
- **Min/Max** values
- **Sample Count** (`n`)

---

## Time Series Generation Methods

### Flow Generation (Standard Method)

Flow data uses a single-attempt generation method for efficiency:

#### Perfect Correlations
```python
# Perfect Positive Correlation (r = 1.0)
if target_correlation ≈ 1.0:
    a = target_std / original_std
    b = target_mean - a * original_mean
    generated_series = a * original_data + b

# Perfect Negative Correlation (r = -1.0)
if target_correlation ≈ -1.0:
    a = -target_std / original_std
    b = target_mean - a * original_mean
    generated_series = a * original_data + b
```

#### Regular Correlations
```python
# Standardize original data
standardized_original = (original_data - μ_orig) / σ_orig

# Generate correlated noise
noise = N(0, 1)  # Standard normal
correlation_factor = √(1 - r²)
standardized_new = r * standardized_original + correlation_factor * noise

# Transform to target distribution
generated_series = standardized_new * target_std + target_mean
```

#### Non-Negativity Enforcement
```python
# Shift negative values
if any(generated_series < 0):
    shift = -min(generated_series) + min_value
    generated_series = generated_series + shift
    
    # Restore target mean
    current_mean = mean(generated_series)
    generated_series = generated_series + (target_mean - current_mean)

# Apply minimum threshold
generated_series = max(generated_series, min_value)
```

### Chemistry Generation (Enhanced Refinement)

Chemistry data uses an enhanced method with iterative refinement to achieve better correlation accuracy, especially for negative correlations.

#### Multi-Attempt Generation
```python
def generate_chemistry_with_correlation_refinement():
    best_series = None
    best_error = ∞
    tolerance = 0.01  # 1% correlation tolerance
    max_attempts = 15
    
    for attempt in range(max_attempts):
        # Generate with different seed
        series = generate_nonnegative_series(seed + attempt * 1000)
        
        # Calculate correlation error
        achieved_correlation = corr(original_data, series)
        error = |achieved_correlation - target_correlation|
        
        # Keep best result
        if error < best_error:
            best_series = series
            best_error = error
        
        # Early stopping if within tolerance
        if error ≤ tolerance:
            break
    
    return post_process_correlation(best_series)
```

#### Post-Processing Correlation Adjustment
```python
def adjust_correlation_post_generation():
    current_correlation = corr(original_data, series)
    
    if |current_correlation - target_correlation| > 0.02:  # 2% threshold
        # Standardize original data
        original_standardized = (original_data - μ_orig) / σ_orig
        
        # Create correlation component
        correlation_component = target_correlation * original_standardized * σ_series
        
        # Blend with adjustment factor
        α = 0.15  # 15% blending
        adjusted_series = (1 - α) * series + α * (correlation_component + μ_series)
        
        # Ensure non-negativity and mean preservation
        adjusted_series = max(adjusted_series, min_value)
        adjusted_series = adjusted_series + (target_mean - mean(adjusted_series))
        
        # Validate improvement
        new_correlation = corr(original_data, adjusted_series)
        if |new_correlation - target_correlation| < |current_correlation - target_correlation|:
            return adjusted_series
    
    return series
```

---

## Load Calculations

### Load Formula

Pollutant loads are calculated using the standard formula:

```
Load = 0.0864 × Chemistry × Flow
```

Where:
- **0.0864** = Conversion factor (mg/L × m³/s → kg/day)
- **Chemistry** = Concentration (mg/L)
- **Flow** = Discharge (m³/s)
- **Load** = Mass flux (kg/day)

### Vectorized Implementation

The system uses numpy broadcasting for efficient calculation of all load combinations:

```python
# Create broadcast arrays
flow_broadcast = flow_data[:, np.newaxis, :]      # (175, 1, 396)
chem_broadcast = chem_data[np.newaxis, :, :]      # (1, 225, 396)

# Calculate all loads simultaneously
generated_loads = 0.0864 * chem_broadcast * flow_broadcast  # (175, 225, 396)
```

This calculates **175 × 225 × 396 = 15.6 million** load values in a single vectorized operation.

### Tuple Generation

For each scenario combination, the system creates tuples containing:

```python
tuple_structure = {
    'flow_combination_id': 'M100_V100_C0.80',
    'chem_combination_id': 'M120_V80_C-0.50',
    'scenario_id': 'F_M100_V100_C0.80_C_M120_V80_C-0.50',
    'date': '2020-01-01',
    'flow_input_value': 1.5,
    'flow_generated_value': 1.8,
    'chem_input_value': 45.2,
    'chem_generated_value': 38.7,
    'input_load': 0.0864 * 45.2 * 1.5,      # = 5.856
    'generated_load': 0.0864 * 38.7 * 1.8   # = 6.022
}
```

---

## Statistical Analysis

### Load Comparison Statistics

For each scenario, the system computes comprehensive statistics comparing input loads versus generated loads.

#### Basic Statistics
```python
# Descriptive statistics
input_load_mean = Σ(input_loads) / n
input_load_std = √(Σ(input_loads - μ_input)² / (n-1))
input_load_min = min(input_loads)
input_load_max = max(input_loads)

# Same calculations for generated loads
generated_load_mean = Σ(generated_loads) / n
generated_load_std = √(Σ(generated_loads - μ_generated)² / (n-1))
generated_load_min = min(generated_loads)
generated_load_max = max(generated_loads)
```

#### Correlation Analysis
```python
# Pearson correlation coefficient
correlation = Σ((x_i - μ_x)(y_i - μ_y)) / √(Σ(x_i - μ_x)² * Σ(y_i - μ_y)²)

where:
    x_i = input_loads[i]
    y_i = generated_loads[i]
    μ_x = input_load_mean
    μ_y = generated_load_mean
```

#### Linear Regression (Manual Implementation)
```python
# Calculate slope and intercept
x_mean = mean(input_loads)
y_mean = mean(generated_loads)

numerator = Σ((input_loads - x_mean) * (generated_loads - y_mean))
denominator = Σ((input_loads - x_mean)²)

slope = numerator / denominator
intercept = y_mean - slope * x_mean

# Calculate R-squared
y_predicted = slope * input_loads + intercept
ss_residual = Σ((generated_loads - y_predicted)²)
ss_total = Σ((generated_loads - y_mean)²)
r_squared = 1 - (ss_residual / ss_total)
```

#### Error Metrics
```python
# Root Mean Square Error
rmse = √(Σ((input_loads - generated_loads)²) / n)

# Mean Absolute Error  
mae = Σ(|input_loads - generated_loads|) / n
```

---

## Database Design

### Normalized Schema

The database uses a normalized design to eliminate data redundancy:

#### Input Data Tables
```sql
-- Store input measurements once
input_flow(date PRIMARY KEY, input_value)
input_chem(date PRIMARY KEY, input_value)
```

#### Lookup Tables
```sql
-- Store combination parameters
flow_combinations(
    combination_id PRIMARY KEY,  -- e.g., 'M100_V100_C0.80'
    mean_percentage,             -- 60, 80, 100, 120, 140
    variance_percentage,         -- 60, 80, 100, 120, 140  
    correlation                  -- 0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 1.0
)

chem_combinations(
    combination_id PRIMARY KEY,  -- e.g., 'M120_V80_C-0.50'
    mean_percentage,             -- 60, 80, 100, 120, 140
    variance_percentage,         -- 60, 80, 100, 120, 140
    correlation                  -- -1.0, -0.75, -0.5, -0.25, 0, 0.25, 0.5, 0.75, 1.0
)
```

#### Generated Data Tables
```sql
-- Store only generated values (normalized)
Flows(
    id PRIMARY KEY,
    combination_id REFERENCES flow_combinations,
    date REFERENCES input_flow,
    generated_value
)

Chem(
    id PRIMARY KEY,
    combination_id REFERENCES chem_combinations,
    date REFERENCES input_chem,
    generated_value
)
```

#### Load Analysis Tables
```sql
-- Flow:chemistry tuples with calculated loads
Loads(
    id PRIMARY KEY,
    flow_combination_id,
    chem_combination_id,
    scenario_id,
    date,
    flow_input_value,
    flow_generated_value,
    chem_input_value,
    chem_generated_value,
    input_load,      -- 0.0864 * chem_input * flow_input
    generated_load   -- 0.0864 * chem_generated * flow_generated
)

-- Comprehensive statistics for each scenario
loads_statistics(
    scenario_id PRIMARY KEY,
    flow_combination_id,
    chem_combination_id,
    n_points,
    
    -- Flow parameters and achievements
    flow_mean_percentage,
    flow_variance_percentage,
    flow_target_correlation,
    flow_achieved_correlation,
    [additional flow statistics...],
    
    -- Chemistry parameters and achievements  
    chem_mean_percentage,
    chem_variance_percentage,
    chem_target_correlation,
    chem_achieved_correlation,
    [additional chemistry statistics...],
    
    -- Load comparison statistics
    correlation,
    linear_slope,
    linear_intercept,
    r_squared,
    rmse,
    mean_absolute_error
)
```

### Views for Backward Compatibility

```sql
-- Recreate original table structure
CREATE VIEW Flows_view AS
SELECT 
    f.id,
    f.combination_id,
    f.date,
    i.input_value,
    f.generated_value
FROM Flows f
JOIN input_flow i ON f.date = i.date;

CREATE VIEW Chem_view AS
SELECT 
    c.id,
    c.combination_id,
    c.date,
    i.input_value,
    c.generated_value
FROM Chem c
JOIN input_chem i ON c.date = i.date;

-- Comprehensive metadata view
CREATE VIEW comprehensive_metadata AS
SELECT 
    ls.scenario_id,
    fc.mean_percentage as flow_mean_pct,
    fc.correlation as flow_target_correlation,
    fm.achieved_correlation as flow_achieved_correlation,
    cc.mean_percentage as chem_mean_pct,
    cc.correlation as chem_target_correlation,
    cm.achieved_correlation as chem_achieved_correlation,
    ls.correlation as load_correlation,
    ls.rmse,
    ls.r_squared
FROM loads_statistics ls
JOIN flow_combinations fc ON ls.flow_combination_id = fc.combination_id
JOIN chem_combinations cc ON ls.chem_combination_id = cc.combination_id
JOIN flow_metadata fm ON ls.flow_combination_id = fm.combination_id
JOIN chem_metadata cm ON ls.chem_combination_id = cm.combination_id;
```

---

## Performance Optimizations

### Vectorized Operations

#### Before Optimization (Nested Loops)
```python
# Inefficient: 15.6 million individual operations
for flow_result in flow_results:           # 175 iterations
    for chem_result in chem_results:       # 225 iterations
        for date in dates:                 # 396 iterations
            load = 0.0864 * chem_value * flow_value
```

#### After Optimization (Vectorized)
```python
# Efficient: Single vectorized operation
flow_matrix = np.array([...])              # (175, 396)
chem_matrix = np.array([...])              # (225, 396)

flow_broadcast = flow_matrix[:, np.newaxis, :]    # (175, 1, 396)
chem_broadcast = chem_matrix[np.newaxis, :, :]    # (1, 225, 396)

all_loads = 0.0864 * chem_broadcast * flow_broadcast  # (175, 225, 396)
```

**Performance Gain:** ~10-50x faster for load calculations

### Chunked Processing

```python
# Process in chunks to manage memory
chunk_size = 50  # Process 50 flow combinations at a time

for chunk_start in range(0, len(flow_results), chunk_size):
    chunk_end = min(chunk_start + chunk_size, len(flow_results))
    flow_chunk = flow_results[chunk_start:chunk_end]
    
    # Vectorized operations for this chunk
    process_chunk(flow_chunk, all_chem_results)
    
    # Free memory after each chunk
    del chunk_data
```

### Database Optimizations

```sql
-- Performance pragma settings during bulk operations
PRAGMA journal_mode=WAL;        -- Better concurrency
PRAGMA synchronous=NORMAL;      -- Faster writes
PRAGMA cache_size=100000;       -- More memory for caching
PRAGMA temp_store=MEMORY;       -- Use RAM for temporary data

-- Batch inserts with transactions
BEGIN TRANSACTION;
INSERT INTO table VALUES (...);  -- 5000 records at once
COMMIT;

-- Strategic indexing
CREATE INDEX idx_loads_scenario ON Loads(scenario_id);
CREATE INDEX idx_flows_combo ON Flows(combination_id);
```

### Expected Performance Improvements

| Operation | Before | After | Improvement |
|-----------|---------|--------|-------------|
| Tuple Creation | 30-60 min | 2-5 min | **10-20x faster** |
| Statistics Calculation | 5-10 min | 1-2 min | **5-10x faster** |
| Database Operations | 10-15 min | 3-5 min | **3-5x faster** |
| **Total Runtime** | **45-85 min** | **6-12 min** | **~10x faster** |

---

## Configuration

### JSON Configuration Structure

```json
{
    "flow": {
        "input_csv_file": "Flows.csv",
        "mean_percentages": [60, 80, 100, 120, 140],
        "variance_percentages": [60, 80, 100, 120, 140],
        "correlations": [0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 1.0],
        "min_value": 0.001,
        "random_seed": 42
    },
    "chemistry": {
        "input_csv_file": "Chemistry.csv",
        "mean_percentages": [60, 80, 100, 120, 140],
        "variance_percentages": [60, 80, 100, 120, 140],
        "correlations": [-1.0, -0.75, -0.5, -0.25, 0, 0.25, 0.5, 0.75, 1.0],
        "min_value": 0.001,
        "random_seed": 42
    },
    "output_database_file": "LoadsDemo.db"
}
```

### Parameter Combinations

**Flow Combinations:** 5 × 5 × 7 = **175 combinations**
**Chemistry Combinations:** 5 × 5 × 9 = **225 combinations**
**Total Scenarios:** 175 × 225 = **39,375 scenarios**

Each scenario contains ~396 daily load calculations, resulting in approximately **15.6 million** individual load computations.

---

## Usage Examples

### Basic Usage

```bash
# Run with default configuration
python cq_dual_generator.py

# Run with custom configuration
python cq_dual_generator.py --config my_config.json

# Run with verification test
python cq_dual_generator.py --test
```

### Query Examples

```sql
-- Find scenarios with high correlation accuracy
SELECT scenario_id, flow_achieved_correlation, chem_achieved_correlation, 
       correlation as load_correlation, rmse
FROM loads_statistics 
WHERE ABS(flow_achieved_correlation - flow_target_correlation) < 0.02
  AND ABS(chem_achieved_correlation - chem_target_correlation) < 0.02
ORDER BY rmse;

-- Analyze how chemistry correlation affects load statistics
SELECT chem_target_correlation, 
       COUNT(*) as scenario_count,
       AVG(correlation) as avg_load_correlation,
       AVG(rmse) as avg_rmse
FROM loads_statistics 
GROUP BY chem_target_correlation
ORDER BY chem_target_correlation;

-- Find best performing scenarios for specific parameter ranges
SELECT scenario_id, flow_mean_percentage, chem_mean_percentage, 
       correlation, rmse, r_squared
FROM loads_statistics 
WHERE flow_mean_percentage BETWEEN 80 AND 120 
  AND chem_mean_percentage BETWEEN 80 AND 120
  AND flow_variance_percentage = 100
  AND chem_variance_percentage = 100
ORDER BY r_squared DESC, rmse ASC
LIMIT 10;
```

---

## API Reference

### Main Classes

#### `CombinedFlowChemistryGenerator`

**Constructor:**
```python
def __init__(self, random_seed=42):
    """Initialize generator with random seed for reproducibility."""
```

**Key Methods:**

```python
def load_config(self, config_file):
    """Load and validate JSON configuration file."""
    
def read_data(self, csv_file, data_type):
    """Read and clean CSV input data."""
    
def generate_combinations_for_dataset(self, original_stats, params, data_type):
    """Generate all parameter combinations for flow or chemistry."""
    
def create_flow_chemistry_tuples(self, flow_stats, flow_results, chem_stats, chem_results):
    """Create flow:chemistry pairs and calculate loads using vectorized operations."""
    
def calculate_load_statistics(self, tuple_data, flow_results, chem_results):
    """Compute comprehensive statistics for load comparisons."""
    
def save_to_database(self, flow_stats, flow_results, chem_stats, chem_results, db_path):
    """Save all results to normalized SQLite database."""
```

### Specialized Methods

```python
def generate_chemistry_with_correlation_refinement(self, original_data, target_correlation, 
                                                  target_mean, target_variance, seed, max_attempts=15):
    """Enhanced chemistry generation with iterative correlation refinement."""
    
def adjust_correlation_post_generation(self, series, original_data, target_correlation, target_mean):
    """Fine-tune correlation through post-processing adjustment."""
```

### Configuration Validation

The system validates:
- Required configuration sections (`flow`, `chemistry`, `output_database_file`)
- Required parameters in each section
- File existence for input CSV files
- Numeric parameter ranges
- Database write permissions

### Error Handling

Common error scenarios:
- **Missing configuration file:** Creates default template
- **Invalid CSV format:** Reports parsing errors with line numbers
- **Date parsing failures:** Attempts multiple formats before failing
- **Database connection issues:** Provides detailed error messages
- **Memory limitations:** Uses chunked processing to prevent overflow

---

## Dependencies

### Required Python Packages

```python
pandas>=1.3.0      # Data manipulation and CSV processing
numpy>=1.20.0      # Numerical computations and vectorization
sqlite3            # Database operations (built-in)
json               # Configuration file processing (built-in)
argparse           # Command-line interface (built-in)
os                 # File system operations (built-in)
```

### System Requirements

- **Python:** 3.7 or higher
- **Memory:** 4GB+ recommended for large datasets
- **Storage:** ~500MB for database with 39,375 scenarios
- **CPU:** Multi-core recommended for chunked processing

---

## Troubleshooting

### Common Issues

**1. Memory Errors**
- Reduce `chunk_size` in vectorized operations
- Process fewer combinations at once
- Increase system RAM or use system with more memory

**2. Slow Performance**
- Verify numpy and pandas are using optimized BLAS libraries
- Reduce number of chemistry correlation refinement attempts
- Use SSD storage for database operations

**3. Correlation Accuracy**
- Increase `max_attempts` for chemistry refinement
- Adjust `tolerance` and `alpha` parameters
- Check for extreme outliers in input data

**4. Database Issues**
- Ensure sufficient disk space (estimate: scenarios × dates × 2KB)
- Check write permissions in target directory
- Verify SQLite version compatibility

---

## Future Enhancements

### Potential Improvements

1. **Parallel Processing:** Multi-process chemistry generation
2. **Advanced Correlation Methods:** Copula-based correlation generation
3. **Interactive Configuration:** Web-based parameter selection
4. **Real-time Monitoring:** Progress dashboard during generation
5. **Export Capabilities:** CSV/Excel export of results
6. **Validation Tools:** Statistical validation of generated series
7. **Visualization:** Built-in plotting capabilities for results analysis

### Scalability Considerations

- **Distributed Computing:** Spark/Dask integration for larger datasets
- **Database Alternatives:** PostgreSQL for production environments
- **Cloud Integration:** AWS/Azure deployment options
- **API Development:** REST API for remote access

---

*This documentation covers version 1.0 of the Combined Flow and Chemistry Time Series Generator. For updates and additional resources, please refer to the project repository.*

