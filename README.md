# **NL2JsonConverter**
A .NET 8 library that intelligently converts natural language text into structured JSON objects using AI-powered schema extraction and self-correction.
Overview
NL2JsonConverter leverages Large Language Models (LLMs) to transform unstructured English text into strongly-typed JSON that conforms to predefined C# class schemas. The library uses a two-pass approach: initial extraction followed by type correction and validation.
# Key Features
•	Schema-Driven Conversion: Automatically generates JSON from natural language based on C# type definitions
•	Self-Correcting AI: Two-phase processing ensures data type accuracy and schema compliance
•	Validation Engine: Built-in validation with detailed error reporting for missing or invalid fields
•	Flexible Input: Handles complex nested objects, arrays, enums, and polymorphic types
•	Rule-Based Customization: Supports external rule files for domain-specific extraction logic
•	Type Safety: Ensures proper handling of .NET types including DateTime, enums, and collections
# Architecture
# Core Components
•	EnglishToJsonConverterUtility: Main converter with self-correction capabilities
•	SelfCorrectorLLamaService: HTTP client wrapper for LLM API communication (Aviator/Meta LLaMA)
•	ClassSchemaBuilder: Dynamically generates JSON schemas from C# type definitions
•	ConverterUtility: Alternative converter implementation with similar functionality
# Conversion Flow
1.	Extraction Phase: Parses natural language and extracts structured data based on schema
2.	Correction Phase: Validates and corrects data types, handles edge cases, and applies custom rules
3.	Output: Returns clean JSON or detailed validation errors

# Usage Examples
var ai = new SelfCorrectorLLamaService("<API_KEY>", "<ENDPOINT>");
var converter = new EnglishToJsonConverterUtility(ai);

string text = "Create an employee profile: Id=101, Amit Sharma, FullTime...";
string json = await converter.ConvertAsyncWithSelfCorrection<Employee>(text);

# Supported Scenarios
•	Employee profiles with nested addresses and contacts
•	Complex objects with projects, skills, and certifications
•	E-commerce cart creation with license attributes
•	Custom domain models with polymorphic properties
# Technology Stack
•	.NET 8 (C# 12.0)
•	System.Text.Json for serialization
•	Meta LLaMA 4 Maverick via Aviator API endpoint
•	HttpClient for async API communication
# Requirements
•	.NET 8 SDK
•	Valid API key and endpoint for LLaMA model access
•	C# models with appropriate data annotations for schema generation
