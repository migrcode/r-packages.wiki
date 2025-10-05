## Headlines (4 levels)

```r
################################################################################
# LEVEL 1: DATA EXTRACTION AND PREPROCESSING
# This section covers input reading, basic cleaning, and column renaming steps.
################################################################################

#------------------------------------------------------------------------------#
# LEVEL 2: Load and Inspect Raw Data                                           #
#------------------------------------------------------------------------------#

############################################################
# LEVEL 3: Clean Values
# Remove duplicates, handle missing values, and recode data.
############################################################

########################################
# LEVEL 4: Apply Specific Recoding Rules
# Adjust category mappings and ensure consistency.
########################################
```

## Optional: Use snippets in RStudio

* Tools > Global Options > Code > Edit Snippets > R

```r
snippet lvl1
	################################################################################
	# ${1:LEVEL 1: Title}
	# ${2:Description of section.}
	################################################################################

snippet lvl2
	#------------------------------------------------------------------------------#
	# ${1:LEVEL 2: Title}
	#------------------------------------------------------------------------------#

snippet lvl3
	############################################################
	# ${1:LEVEL 3: Title}
	# ${2:Description of subsection.}
	############################################################

snippet lvl4
	########################################
	# ${1:LEVEL 4: Title}
	# ${2:Short description.}
	########################################
```

* Usage: Type lvl1 + TAB to insert a formatted section header.