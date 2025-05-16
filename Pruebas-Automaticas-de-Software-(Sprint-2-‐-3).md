| **Funcionalidad**                             | **Tipo de Prueba**                           | **Justificación**                                                                                                                                     |
|-----------------------------------------------|----------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Registro e inicio de sesión de usuario         | E2E, Escenarios, Integración                 | Verificar todo el flujo desde que un estudiante se registra hasta que puede acceder a su cuenta. Implica múltiples componentes: frontend, backend, BD. |
| Publicar un producto en el catálogo            | Escenarios, Integración, Golden              | Validar que el proceso de publicación funcione bien y que la UI renderice correctamente (Golden). Se integran formularios, validaciones y base de datos. |
| Actualización de stock e inventario            | Unitarias, Integración                       | Verificar que se reste el stock correctamente después de cada compra. Coordina lógica de negocio con la base de datos.                                |
| Visualización del catálogo                     | Golden, Performance                          | Asegurar que la UI se mantenga visualmente coherente. Medir tiempos de carga para catálogos grandes.                                                  |
| Notificaciones al vendedor                     | Integración, Unitarias                       | Probar que cuando alguien compra, el vendedor reciba la notificación. Incluye lógica y comunicación entre servicios.                                  |
| Gestión de perfiles (avatar, bio, redes)       | Escenarios, Golden                           | Validar que un usuario pueda personalizar su perfil y que la interfaz se muestre correctamente.                                                       |
| Rendimiento bajo carga                         | Performance                                  | Medir cómo se comporta el sistema cuando muchos estudiantes están comprando al mismo tiempo.                                                          |
| Subastas: creación y visualización             | E2E, Integración, Golden                     | Asegurar que las empresas puedan crear subastas correctamente y que los usuarios las visualicen bien desde frontend y backend.                        |
| Pujas en subastas                              | E2E, Unitarias, Escenarios                   | Validar que el flujo de pujas funcione, se actualicen los montos y se respeten reglas como "la puja más alta".                                        |
| Cierre de sesión                               | E2E, Escenarios                              | Confirmar que un usuario puede cerrar sesión limpiamente y se redirige al login o inicio.                                                             |
| Despliegue de la app en AWS                    | Manual, E2E                                  | Verificar que el sistema sea accesible públicamente desde servidores en la nube. Implica configuración, seguridad y entorno de producción.            |
| Instalación y ejecución del APK en Android     | Manual, E2E                                  | Asegurar que la app móvil se puede instalar en dispositivos Android, inicia correctamente y mantiene conexión con backend.                            |

============================= test session starts =============================
platform win32 -- Python 3.13.2, pytest-8.3.5, pluggy-1.6.0
rootdir: D:\JJ\P2P-Back
plugins: anyio-4.8.0
collected 5 items

company_automatic_test.py ...FF                                          [100%]

================================== FAILURES ===================================
_____________________________ test_delete_company _____________________________

    def test_delete_company():
        company_id = "un_uuid_valido_aqui"  # Pon el UUID de una compa├▒├¡a que exista en la base de datos para probar
    
        response = client.delete(f"/company/{company_id}")
>       assert response.status_code == 200
E       assert 422 == 200
E        +  where 422 = <Response [422 Unprocessable Entity]>.status_code

company_automatic_test.py:43: AssertionError
__________________________ test_get_company_products __________________________

    def test_get_company_products():
        company_id = "un_uuid_valido_aqui"  # Pon un UUID v├ílido de compa├▒├¡a
    
        response = client.get(f"/company/products/{company_id}")
>       assert response.status_code == 200
E       assert 422 == 200
E        +  where 422 = <Response [422 Unprocessable Entity]>.status_code

company_automatic_test.py:50: AssertionError
============================== warnings summary ===============================
env\Lib\site-packages\pydantic\_internal\_config.py:295: 18 warnings
  D:\JJ\P2P-Back\env\Lib\site-packages\pydantic\_internal\_config.py:295: PydanticDeprecatedSince20: Support for class-based `config` is deprecated, use ConfigDict instead. Deprecated in Pydantic V2.0 to be removed in V3.0. See Pydantic V2 Migration Guide at https://errors.pydantic.dev/2.10/migration/
    warnings.warn(DEPRECATION_MESSAGE, DeprecationWarning)

env\Lib\site-packages\pydantic\_internal\_config.py:345
  D:\JJ\P2P-Back\env\Lib\site-packages\pydantic\_internal\_config.py:345: UserWarning: Valid config keys have changed in V2:
  * 'orm_mode' has been renamed to 'from_attributes'
    warnings.warn(message, UserWarning)

Models\users.py:6
  D:\JJ\P2P-Back\Models\users.py:6: MovedIn20Warning: The ``declarative_base()`` function is now available as sqlalchemy.orm.declarative_base(). (deprecated since: 2.0) (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)
    Base = declarative_base()

Models\company.py:10
  D:\JJ\P2P-Back\Models\company.py:10: MovedIn20Warning: The ``declarative_base()`` function is now available as sqlalchemy.orm.declarative_base(). (deprecated since: 2.0) (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)
    Base = declarative_base()

Models\products.py:9
  D:\JJ\P2P-Back\Models\products.py:9: MovedIn20Warning: The ``declarative_base()`` function is now available as sqlalchemy.orm.declarative_base(). (deprecated since: 2.0) (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)
    Base = declarative_base()

Models\auction.py:10
  D:\JJ\P2P-Back\Models\auction.py:10: MovedIn20Warning: The ``declarative_base()`` function is now available as sqlalchemy.orm.declarative_base(). (deprecated since: 2.0) (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)
    Base = declarative_base()

Models\auction_bids.py:10
  D:\JJ\P2P-Back\Models\auction_bids.py:10: MovedIn20Warning: The ``declarative_base()`` function is now available as sqlalchemy.orm.declarative_base(). (deprecated since: 2.0) (Background on SQLAlchemy 2.0 at: https://sqlalche.me/e/b8d9)
    Base = declarative_base()

company_automatic_test.py::test_update_company
  D:\JJ\P2P-Back\Services\Companies.py:39: PydanticDeprecatedSince20: The `dict` method is deprecated; use `model_dump` instead. Deprecated in Pydantic V2.0 to be removed in V3.0. See Pydantic V2 Migration Guide at https://errors.pydantic.dev/2.10/migration/
    companyUpdate = company_repo.updateByName("Name", company.name, company.dict(exclude_unset=True))

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ===========================
FAILED company_automatic_test.py::test_delete_company - assert 422 == 200
FAILED company_automatic_test.py::test_get_company_products - assert 422 == 200
================== 2 failed, 3 passed, 25 warnings in 1.47s ===================


![image](https://github.com/user-attachments/assets/35c21c65-f16d-4884-8f63-aa07e6ddae9f)
![image](https://github.com/user-attachments/assets/6386cc52-f452-4d71-b6fa-f0e4c7bc7584)
![image](https://github.com/user-attachments/assets/6e592d6b-4234-481a-952e-497dfee4fbe6)
![image](https://github.com/user-attachments/assets/738f6b3b-4fd4-4ce1-9353-1250b5b54d32)


