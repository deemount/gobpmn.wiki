## common

ElementProcessor handles BPMN element processing

```go
func (ep *ElementProcessor) Cleanup()
func (ep *ElementProcessor) ProcessElementsWithContext(ctx context.Context) error
func (ep *ElementProcessor) ProcessStandalone(ctx context.Context) error
func (ep *ElementProcessor) createProcessingConfig(processIdx int, field reflect.Value) *ProcessingConfig
func (ep *ElementProcessor) nextHash(fieldIdx int) string
func (ep *ElementProcessor) processElement() error
func (ep *ElementProcessor) processField(processIdx int, fieldIdx int, config *ProcessingConfig) error
func (ep *ElementProcessor) processMultipleElements() error
func (ep *ElementProcessor) processProcess(processIdx int, field reflect.Value) error
func (ep *ElementProcessor) processStructField(field reflect.Value, fieldType reflect.StructField, fieldIdx int, config *ProcessingConfig) error
func (ep *ElementProcessor) registerHandlers()
```