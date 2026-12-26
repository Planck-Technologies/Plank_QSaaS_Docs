# Installation

The SDK needs Python 3.8 or later. It has no dependencies.

=== "pip"

    ```bash
    pip install planck_sdk
    ```

=== "Virtual environment"

    ```bash
    python -m venv planck_env
    source planck_env/bin/activate  # Windows: planck_env\Scripts\activate
    pip install planck_sdk
    ```

=== "Jupyter or Colab"

    ```python
    !pip install -q planck_sdk
    ```

Check the installed version:

```bash
python -c "import planck_sdk; print(planck_sdk.__version__)"
```

To update, run `pip install --upgrade planck_sdk`. If you come from version 1, read
[Migrating from 1.x](migration.md) first.

## API key

1. Sign in at [www.plancktechnologies.xyz](https://www.plancktechnologies.xyz).
2. Go to **Settings → API Keys** and generate a key. It is only shown once.
3. Store it in an environment variable, not in your source code:

=== "Linux or macOS"

    ```bash
    export PLANCK_API_KEY="your-api-key"
    ```

=== "Windows PowerShell"

    ```powershell
    $env:PLANCK_API_KEY = "your-api-key"
    ```

## Test the connection

```python
import os
from planck_sdk import PlanckUser

user = PlanckUser(api_key=os.environ["PLANCK_API_KEY"])
print(user.ping())  # True if the platform can be reached
```

If this prints `False`, call `user.health_check()` to see the error. See also
[Errors and limits](guides/errors.md).
